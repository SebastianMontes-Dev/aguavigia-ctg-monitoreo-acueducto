# Sustentación del backend: qué decir, cómo decirlo y qué te pueden preguntar

Guía de estudio para la exposición del backend de AguaVigía CTG: arquitectura, bases de datos, seguridad, ingesta, simulación y calidad.
Cada respuesta sale de `docs/` (ADR, guías), del código de `backend/` y de `scripts/`. Donde hay una cifra que cambia con el tiempo, está marcada con ⚠ y
conviene confirmarla el mismo día (ver §14).

**Cómo usarla:** lee primero §0 y §1 (la historia y el vocabulario). Después estudia por bloques. Las preguntas están escritas como las haría un profesor;
la respuesta va en «Cómo decirlo» (para decirla casi tal cual) y, cuando hace falta, «Detalle» (para sostener una repregunta).

---

## 0. La historia en 60 segundos

> «AguaVigía no resuelve un problema hidráulico: resuelve un **vacío de información**. Cuando se corta el agua, el aviso oficial promete una duración y
> nadie mide si se cumplió. Nuestro backend recoge los avisos oficiales de Acuacar, deja que los vecinos reporten lo que ocurre, **cruza ambas fuentes** y publica un
> **Índice de Cumplimiento** por barrio: qué tanto coincide lo prometido con lo real.
>
> Es un **monolito en Spring Boot con Arquitectura Limpia**: el negocio en el centro, en Java puro, y la tecnología alrededor. Usa **tres almacenes con tres papeles**:
> MongoDB es la fuente de verdad, PostgreSQL es una copia derivada para análisis con SQL, y Redis guarda solo estado temporal. Nada llega al mapa público sin
> verificación, y lo probamos con más de dos mil pruebas automáticas y una **simulación** que corre un día entero de cortes en minutos.»

### Los 10 mensajes que no se pueden quedar sin decir

1. **Problema:** vacío de información, no hidráulico.
2. **Arquitectura Limpia** (puertos y adaptadores): el dominio no conoce Spring ni Mongo, y una prueba ArchUnit lo hace cumplir.
3. **MongoDB = fuente de verdad; PostgreSQL = copia derivada; Redis = estado efímero.** Si caen Redis o PostgreSQL, el sistema sigue.
4. **Un solo escritor del estado de un barrio** (`ResolutorDeEstadoSector`): el estado es una función de las afirmaciones de cada fuente, no lo escribe cada fuente por su cuenta.
5. **Un falso «con servicio» es peor que «sin datos»:** ante la duda, no se publica.
6. **Nada se publica sin la frase exacta del boletín que lo respalde** (ética de datos y compuertas de publicación).
7. **Consenso con composición:** alcanzar un umbral de votos no basta; hace falta diversidad (verificación y redes distintas).
8. **Índice de Cumplimiento por par corte-barrio, sumando duraciones** (no promediando porcentajes).
9. **Simulación = demo + prueba de aceptación en CI:** ya encontró dos bugs de producción que miles de pruebas unitarias no veían.
10. **Honestidad:** un nodo de Mongo, sin autenticación en Mongo/Redis, todo en local. Son límites documentados, no descuidos.

---

## 1. Vocabulario que suena profesional (y qué significa)

| Término | Qué significa, en una frase | Dónde se ve en el proyecto |
|---|---|---|
| **Fuente de verdad** (*source of truth*) | La base cuyo dato manda si dos discrepan | Mongo |
| **Copia derivada** | Datos calculados desde la fuente de verdad, que se pueden reconstruir | PostgreSQL (ADR-100) |
| **Estado efímero** | Datos que pueden perderse sin perder negocio | Redis |
| **Puerto / adaptador** | Interfaz que el dominio define / clase que la implementa con una tecnología | `ReporteCiudadanoRepository` / `ReporteCiudadanoMongoAdapter` |
| **Inversión de dependencias** | El código de alto nivel (negocio) no depende del de bajo nivel (BD); ambos dependen de una interfaz | Toda la arquitectura |
| **Caso de uso** | Una acción completa del sistema, una clase = una acción | `RegistrarReporteService` |
| **Idempotente** | Repetir la operación da el mismo resultado | La copia a PostgreSQL, la siembra, el generador de datos |
| **Consistencia eventual** | Dos almacenes pueden diferir un rato y acaban coincidiendo | Mongo → PostgreSQL cada 5 min |
| **Transacción multi-documento** | Varias escrituras como una unidad: todo o nada | Corte + bitácora + estado de barrios |
| **Escritura atómica** | Una sola operación indivisible en un documento | `agregarConfirmacionSiVigente` (`$addToSet`) |
| **Compare-and-set** | Escribir solo si el valor sigue como se leyó | Estado de un barrio; `guardarSiNoCambio` |
| **TTL (Time To Live)** | El índice borra el documento cuando vence | Reportes, tokens, dispositivos, auditoría |
| **Índice `2dsphere`** | Índice geográfico sobre geometrías GeoJSON | `sectores.geometry` |
| **Quórum** | Mínimo de votos para aceptar algo | Consenso de reportes |
| **Determinista** | Misma entrada, misma salida; sin azar ni IA | Extracción por expresiones regulares (ADR-025) |
| **Fail-open / fail-closed** | Qué hacer si un componente falla: dejar pasar / denegar | Sesiones revocadas (cerrado) vs. cupo de verificación (abierto) |
| **Defensa en profundidad** | Varias barreras independientes | Límite por IP + bloqueo por cuenta + TOTP + composición del quórum |
| **Cadena de hashes** | Cada registro guarda el hash del anterior: alterar uno rompe la cadena | `bitacora_inmutable` |
| **Observabilidad** | Poder ver el estado interno desde fuera | `/actuator/health`, métricas D37 |
| **Semilla (seed)** | Valor inicial del azar; misma semilla, mismos datos | Generador de datos sintéticos |

---

## 2. Arquitectura

**P: ¿Qué arquitectura usan y por qué?**
Cómo decirlo: «Arquitectura Limpia con puertos y adaptadores (también llamada hexagonal). Queríamos que las reglas del negocio no dependieran de ninguna tecnología.
Antes era MVC y la lógica se mezclaba en los controladores. Ahora se prueba el negocio sin levantar bases de datos y, cuando añadimos PostgreSQL, no tocamos lo que ya funcionaba» (ADR-001).

**P: ¿Cuáles son las capas y qué hace cada una?**
- `domain/`: Java puro. Entidades (`CorteAgua`, `Sector`, `ReporteCiudadano`), objetos de valor como `record` que validan al construir, reglas (`ResolutorDeEstadoSector`, `CompuertaDePublicacion`, `IndiceCumplimiento`) y los **puertos** (`port/in`, `port/out`).
- `application/`: los casos de uso, uno por clase (`RegistrarReporteService`, `GestionarCorteOficialService`). También Java puro.
- `api/`: controladores REST, DTO y mappers (MapStruct); un único `@RestControllerAdvice` responde errores en RFC 7807.
- `infrastructure/`: los adaptadores (Mongo, Redis, PostgreSQL, JWT, correo, Telegram, SSE, ingesta, fotos).

**P: ¿Dónde está Spring Boot?**
En `CtgApplication` (arranque), en `api/` (Spring Web) y en `infrastructure/` (Spring Data, seguridad, etc.). **`domain/` y `application/` no importan Spring ni MongoDB** (verificado: 0 clases con esos imports).
Quien conecta todo es `CasosDeUsoConfig` (en `infrastructure/config/`), con métodos `@Bean` que crean los casos de uso y les pasan sus adaptadores.

**P: ¿Cómo permite cambiar de tecnología?**
Cómo decirlo: «El dominio define interfaces (`ReporteCiudadanoRepository`) diciendo *qué* necesita; la infraestructura las implementa (`ReporteCiudadanoMongoAdapter`) diciendo *cómo*. Para cambiar de base se escribe otro adaptador que implemente la misma interfaz; el negocio no se entera.
La prueba viva es PostgreSQL: se añadió después, como un paquete nuevo (`persistence/sql`), sin modificar Mongo.»
Límite honesto: **no hemos reemplazado Mongo por completo**; cambiarlo implica reescribir sus adaptadores (transacciones, `2dsphere`, TTL), no el negocio.

**P: ¿Dónde están las colecciones de Mongo en esta arquitectura?**
En la infraestructura. Hay 16 clases `*Documento` con `@Document(collection = "...")` en `infrastructure/persistence/mongo/`. Cada entidad del dominio (`ReporteCiudadano`) tiene su «ficha» de Mongo (`ReporteCiudadanoDocumento`) y el adaptador convierte entre las dos.
El dominio no sabe que existe una colección llamada `reportes`.

**P: ¿Cómo garantizan que la arquitectura no se rompa?**
Con **ArchUnit** (`ReglaDeOroArchitectureTest`, ADR-002): si `domain/` importa Spring o Mongo, o `application/` depende de `infrastructure/`, **la compilación falla**. También hay reglas para:
- el «único escritor» del estado de un barrio (ADR-087);
- que toda ruta `/api/veedor/**` y `/api/vecino/**` exija un permiso;
- que `domain/` y `application/` no importen JDBC ni Flyway.

**P: ¿Es un monolito? ¿Un monorepo? ¿Por qué no microservicios?**
- **Monorepo:** un repositorio con `backend/`, `frontend/`, `docs/` y `scripts/`, cada uno con su build y su CI. Cómo se guarda el código.
- **Monolito:** el backend es una sola aplicación desplegable (con tareas programadas dentro). Cómo se despliega. El frontend es una aplicación aparte.
- **Por qué no microservicios:** equipo pequeño, entorno local; añadirían red, despliegues y trazabilidad sin beneficio real. Y gracias a los puertos, separar una parte sería factible.
- Evita decir «monolito modular» (no hay módulos Maven) o «microservicios».

**P: ¿Por qué algunos controladores llaman directamente a un puerto de salida, sin caso de uso?**
ADR-015: para consultas de **solo lectura sin regla de negocio** (listar sectores, leer la bitácora) no se inventan casos de uso que solo deleguen. En cuanto la consulta necesite una regla, pasa a ser un caso de uso.
Esto muestra que conocen las excepciones de su propia arquitectura y las tienen documentadas.

**P: ¿Cómo manejan los errores de la API?**
Formato **RFC 7807** (`ProblemDetail`), desde un único `@RestControllerAdvice` (`ManejadorGlobalDeErrores`). Los mensajes son genéricos hacia fuera y la causa va al log (por ejemplo, el 503 de la analítica no revela el esquema de PostgreSQL).

**P: ¿Cómo se documenta la API?**
Contrato en `backend/openapi.yaml` (91 operaciones ⚠). El frontend se construye contra ese contrato y `node scripts/generar-referencia-api.mjs` regenera `docs/api/referencia-de-rutas.md`. Si el backend cambia el contrato, se avisa a Yordy qué adaptar.

**P: ¿Qué tareas programadas hay y cómo evitan duplicarse?**
Ingesta (10 min), planificador de ventanas (1 min), puesta al día de estados, copia analítica (5 min), vigilante (15 min), evaluación de consenso pendiente (1 s), limpieza de fotos huérfanas, etc. (12 clases con `@Scheduled`).
Cada una pasa por **`EjecucionUnica`**, un candado distribuido en Redis, para que con varias instancias corra en una sola. La evaluación de consenso corre en todas, pero cada barrio pendiente lo reserva una sola.

**P: ¿Por qué no hay balanceador de carga? ¿Escala?**
Cómo decirlo: «Hoy corre una instancia porque es un proyecto local y el cuello de botella real sería Mongo, que es un nodo único. Pero el backend ya no guarda estado en memoria: límites, consenso y sesiones revocadas están en Redis, las tareas usan candados distribuidos y el SSE usa pub/sub de Redis. Escalarlo sería añadir réplicas del backend detrás de Nginx, mover las fotos a almacenamiento compartido y dar alta disponibilidad a Mongo.»
No afirmes que ya está probado con varias instancias. Pendientes: fotos en volumen local, `TelegramSondeoJob` pensado para una sola instancia, `container_name` y puerto fijos en el compose.

---

## 3. MongoDB

**P: ¿Por qué MongoDB?**
Tres razones: (1) **documentos con listas dentro** (un corte lleva sus `sectoresAfectados[]` y sus `cierres[]`), (2) **geografía** (211 barrios en GeoJSON con `2dsphere`), (3) **datos que caducan solos** (TTL). ADR-003.

**P: ¿Cuántas colecciones y cuáles?**
16, en cuatro grupos:
- **Territorio:** `sectores`.
- **Reportes ciudadanos:** `reportes`, `dispositivos`, `subidas_foto`.
- **Cortes y bitácora:** `cortes`, `eventos_bitacora`, `propuestas_ingesta`, `documentos_fallidos`, `marcas_ingesta`.
- **Cuentas, avisos y sistema:** `usuarios`, `tokens_cuenta`, `auditoria_cuentas`, `bloqueos_administracion`, `suscripciones`, `suscripciones_telegram`, `config_sistema`.

**P: ¿Por qué un replica set de un solo nodo? ¿Es alta disponibilidad?**
**No.** Existe porque Mongo solo permite **transacciones multi-documento** en modo replica set. Las usamos para registrar/cerrar/anular un corte junto con su bitácora y el estado de sus barrios: todo o nada. Un contenedor de un solo uso (`mongo-init-replica`) ejecuta `rs.initiate` la primera vez y es idempotente.

**P: ¿Dónde usan transacciones y dónde escrituras atómicas?**
- **Transacción:** `TransaccionPort` (con reintento ante `TransientTransactionError`) en gestionar un corte oficial, moderar un reporte, recalcular un barrio, expirar cortes vencidos y revisar propuestas de la ingesta.
- **Escrituras atómicas de un documento:** confirmar un reporte (`$addToSet` con filtro de estado), cambiar su moderación, marcar un enlace de cuenta como usado (dos peticiones con el mismo enlace: gana una).
- Anécdota que demuestra rigor: el reintento de la transacción **nunca se disparaba** porque `MongoTemplate` traducía la excepción antes; se corrigió recorriendo la cadena de causas, con una prueba de dos transacciones reales (ADR-097).

**P: ¿Qué índices tienen y para qué?**
- `sectores.geometry` **2dsphere** (¿a qué barrio pertenece este punto?) y `slug` único.
- `reportes`: `sectorId+timestamp`, `sectorId+huella+timestamp`, `estadoModeracion+timestamp` y **TTL** sobre `timestamp` (365 días).
- `cortes`: `sectoresAfectados`, `finReal`, `estado`.
- `usuarios.correo` único, `tokens_cuenta`, `dispositivos`, `subidas_foto` y `auditoria_cuentas` con TTL.
- Se crean al arrancar, en `IndicesMongo.java`.

**P: ¿Qué es un índice TTL y dónde lo usan?**
Un índice que hace que Mongo borre el documento solo, pasado un tiempo. Reportes (365 días), enlaces de cuenta (al vencer), dispositivos (365 días sin uso), auditoría de vecinos (180 días) y tokens de subida de foto.
Ventaja: la retención se cumple sin escribir código de limpieza.

**P: ¿Cómo saben a qué barrio pertenece una coordenada?**
Consulta `$geoIntersects` sobre el índice `2dsphere` de los polígonos. En la demo, el punto (-75.5365, 10.41236) devuelve MANGA con plan IXSCAN, sin recorrer los 211 polígonos.

**P: ¿Qué NO tiene Mongo aquí?**
- **Integridad referencial:** los ids entre colecciones son texto y los valida la aplicación (en PostgreSQL sí hay claves foráneas).
- **Autenticación:** Mongo y Redis corren sin ella; es aceptable solo porque los puertos se publican únicamente en `127.0.0.1`.
- **Alta disponibilidad:** un nodo.
- El secreto TOTP está **en claro** en Mongo (riesgo aceptado: cifrarlo exige una clave persistente que rompería el arranque sin configuración).

**P: ¿Cómo manejan las copias de seguridad?**
Scripts `backup-mongo.sh` / `restore-mongo.sh` (`mongodump`/`mongorestore`) y los equivalentes de fotos y PostgreSQL. **Son manuales, no automáticos.**

**P: ¿Qué se guarda de un reporte y qué privacidad hay?**
Coordenadas **redondeadas a 3 decimales (~110 m)**, huella de dispositivo emitida por el servidor (solo se guarda su SHA-256), un resumen diario de la red (HMAC de la IP que cambia cada día, nunca la IP) y la foto con su SHA-256. Los reportes caducan a los 365 días.

---

## 4. Redis

**P: ¿Para qué se usa Redis y qué pasa si se vacía?**
Solo estado efímero; ninguna clave es dato del negocio. Si se vacía, se pierde la caché, los límites y la ventana de consenso, pero ni un dato real. Al arrancar, la ventana de consenso **se repuebla desde Mongo** (`ZADD NX`, ADR-094 punto 6).

**P: ¿Qué guardan, por prefijo?**
| Prefijo | Para qué |
|---|---|
| `rate-limit:` | Límite de peticiones por IP y ruta |
| `cupo:` | Cupo de reportes por dispositivo o cuenta |
| `consenso:sector:` | Ventana de consenso por barrio (ZSET) |
| `login:fallos:`, `login:bloqueo:` | Bloqueo por cuenta y dirección |
| `sesion:revocada:` | Sesiones cerradas antes de vencer |
| `ingesta:visto:` | Deduplicación reciente de la ingesta |
| `tarea-unica:` | Candado para que una tarea corra en una sola instancia |
| `aguavigia:sse:sectores` | Canal pub/sub para avisar a las conexiones en vivo |

**P: ¿Por qué el cupo se reserva con Redis y no contando en Mongo?**
Contar en Mongo y luego guardar deja una ventana donde dos peticiones simultáneas del mismo dispositivo pasan las dos. Un `INCR` de Redis es **atómico** (comentario de `RegistrarReporteService`).

**P: ¿Qué pasa si Redis cae?**
Depende del caso, y es deliberado:
- La caché de sectores falla y el backend **lee de Mongo**.
- Las sesiones revocadas se tratan como **denegadas** (fail-closed, por seguridad).
- El cupo de verificación de barrio **falla abierto** (ADR-090), porque bloquear a un vecino legítimo por una caída es peor.
Ningún dato se pierde.

**P: ¿Cómo funciona el tiempo real?**
**SSE** (Server-Sent Events) más **pub/sub de Redis**: cuando un barrio cambia de estado, el backend publica en `aguavigia:sse:sectores` y cada instancia avisa a sus clientes conectados de que vuelvan a pedir `/api/sectores`. El canal lleva sufijo por modo (`…:simulacion`) para que la simulación no moleste a la real (ADR-097).

**P: ¿Dos bases de Redis?**
La 0 para la instancia real y la 1 para la simulación. El simulador se niega a trabajar si Redis es la base 0.

---

## 5. PostgreSQL

**P: Si Mongo es la principal, ¿para qué PostgreSQL?**
Cómo decirlo: «Para tener un modelo relacional de verdad sobre lo más importante del proyecto: el Índice de Cumplimiento. Claves foráneas, restricciones CHECK, vistas con funciones de ventana. Es una **copia derivada**: Mongo nunca lee de ella, y si se borra entera, la siguiente copia la reconstruye» (ADR-100).
Honestidad: la materia exigía SQL, y el ADR lo dice.

**P: ¿Cómo se llena la copia?**
`CopiaAnaliticaJob` cada 5 minutos (y una vez al arrancar tras 1 minuto, con `EjecucionUnica`). `CopiarAnaliticaService` lee de Mongo con los puertos que ya existían (solo lectura) y escribe en **una sola transacción** de PostgreSQL: upsert de barrios y cortes, reemplazo de los pares, y limpieza de lo que ya no existe. **Idempotente:** repetirla no duplica; si algo falla, queda la copia anterior.

**P: ¿Cómo saben que la copia es correcta?**
Tres capas:
1. Al final de cada copia se **comparan conteos** (barrios, cortes, pares, reportes) y se anota `OK` o `CON_DIFERENCIAS` en `analitica.copia`.
2. El **vigilante** (cada 15 min) compara por barrio pares, cierres, **segundos de cierre** (una suma que cambia si un cierre se mueve) y reportes, y cuenta referencias colgantes. **Avisa; no corrige.**
3. Una **prueba de paridad** (`ParidadMongoPostgresIT`) compara el Índice calculado en Java contra el calculado en SQL con los mismos cortes.

**P: ¿Qué tablas y vistas tiene?**
Tablas (`analitica.*`): `sector`, `corte`, `corte_sector`, `copia`, `reporte_dia`, `vigilancia`, `bitacora_inmutable`. Vistas: `v_par_cerrado`, `v_cumplimiento_por_sector`, `v_cumplimiento_global`, `v_cumplimiento_mensual`, `v_reportes_vigentes`, `v_ranking_barrios` (`RANK()`), `v_tendencia_diaria` (`AVG() OVER` y `LAG`), `v_bitacora_cadena`.

**P: ¿Qué demuestra `corte_sector` de SQL?**
Clave primaria compuesta (`corte_id, sector_id`), dos claves foráneas (una con `ON DELETE CASCADE`), un `CHECK` (un barrio sin cierre no puede traer fuente ni ser provisional) y un índice parcial sobre `cierre_hora`. Todo versionado con **Flyway**.

**P: ¿Qué es la bitácora inmutable?**
Una copia de la bitácora pública donde **solo se agrega**: disparadores rechazan `UPDATE`, `DELETE` y `TRUNCATE`. Además cada fila guarda el **hash SHA-256 de la anterior** (calculado por un disparador `BEFORE INSERT` con candado consultivo para que dos copias simultáneas no encadenen a la misma fila). Reescribir una fila, aunque se esquive el bloqueo, **rompe la cadena**, que comprueba `v_bitacora_cadena`.
Verificado con un PostgreSQL real (`BitacoraInmutableIT`), incluido el caso de un superusuario que apaga el disparador: queda delatado en esa fila.

**P: ¿Cómo evitan que PostgreSQL tumbe el backend?**
Tres trampas cerradas (docs/09 §6.1): (1) **un segundo `PlatformTransactionManager`** habría roto la inyección del de Mongo, así que el de SQL lo crea el adaptador para sí mismo y no es un bean; (2) el pool se crea con `initializationFailTimeout = -1` y **Flyway corre desde el job**, no al arrancar; (3) `management.health.db.enabled: false` para que Actuator no marque `DOWN` todo.
Resultado: con PostgreSQL apagado el backend arranca, está `UP` y solo `/api/analitica/**` responde 503. Hay una prueba (`ArranqueSinPostgresIT`).

**P: ¿Por qué hay dos fórmulas del Índice (Java y SQL)? ¿No es duplicación?**
Sí, y el ADR-100 lo declara como costo: «la fórmula del Índice existe dos veces». Se mitiga con la prueba de paridad. A cambio, el análisis (ranking, tendencia, mensual) sale natural en SQL.

**P: ¿Por qué copia cada 5 minutos y no en tiempo real?**
La analítica no necesita ser instantánea, y engancharla al cierre de un corte habría obligado a tocar `GestionarCorteOficialService` y dejado un fallo de PostgreSQL a un paso del camino de escritura de Mongo. Es configurable (`aguavigia.sql.copia-intervalo-ms`).

**P: ¿Hay datos personales en PostgreSQL?**
No. Solo barrios, cortes, duraciones y **conteos** de reportes por barrio/día/tipo/estado (una prueba comprueba que `reporte_dia` no tiene otras columnas que las seis esperadas). Rol `aguavigia_lector` (`NOLOGIN`): solo `SELECT` sobre las vistas públicas, nunca las tablas.

**P: ¿Y los respaldos de PostgreSQL?**
`backup-postgres.sh` (`pg_dump` custom), `restore-postgres.sh` (restaura en una base **nueva**, nunca encima) y `verificar-respaldo-postgres.sh` (respalda, restaura en base temporal, compara filas por tabla y comprueba la cadena). Manuales.

**P: Si empezaran de cero, ¿usarían las dos bases?** (pregunta incómoda)
Cómo decirlo: «Mongo encaja con reportes, geografía y datos que caducan; PostgreSQL con el Índice y el análisis. Las separamos para que, si PostgreSQL cae, el sistema siga. Para producción, probablemente un PostgreSQL con PostGIS bastaría, porque los datos son bastante relacionales; aquí la materia pedía las dos.»

---

## 6. El dominio: cómo se decide el estado de un barrio

**P: ¿Cuáles son los estados de un barrio?**
Con servicio, sin servicio, presión baja, corte programado, y **sin datos** (por defecto). Un barrio sin dato verificado se publica **sin estado**, no como «con servicio»: un falso «con servicio» es peor que «sin datos» (ADR-014).

**P: ¿Quién cambia el estado de un barrio?**
**Un solo resolutor** (ADR-087): `RecalcularSectorService` reúne lo que afirma cada fuente (boletín de Acuacar, prensa aprobada, corte o cierre del veedor, quórum de vecinos) y se lo da a `ResolutorDeEstadoSector`, una **función pura** de las afirmaciones y de la hora.
Las fuentes solo **aportan afirmaciones**; un reporte, un boletín o el paso del tiempo son motivos para volver a preguntar, no escritores. Una regla ArchUnit lo vigila.
Gana: desaparece el «parpadeo» entre consenso y barrido, y el resolutor se prueba con una **tabla de verdad, sin mocks**.

**P: ¿Cómo funciona el consenso de reportes?**
Ventana en Redis (ZSET) con un **umbral proporcional al barrio**. Pero alcanzar el umbral no basta (ADR-090): al menos **un tercio del sustento** debe tener alguna verificación (ubicación o cuenta) y venir de **N redes distintas** (2 por defecto). Así crear votos falsos ya no es gratis, una ráfaga desde una sola red no mueve el mapa, y el reporte anónimo sigue contando.

**P: ¿Por qué no un tope duro por IP?**
Porque el **CGNAT móvil** haría inalcanzable el quórum para gente legítima. Se prefiere **componer** (verificación + redes distintas) a topar. Y para la cola de moderación hay una **señal de red** (ráfaga de 5 reportes en 30 min) que **no bloquea nada**: avisa al veedor.

**P: ¿Las buenas y las malas noticias se tratan igual?**
No: «las malas noticias viajan rápido y las buenas despacio». Confirmar un restablecimiento pide `max(2, ceil(umbral/2))` vecinos; la promesa vencida no prueba que volvió el agua; un estado que solo sostienen vecinos caduca a las 24 h sin reportes nuevos.

**P: ¿Cómo se cierra un corte?**
**Barrio por barrio** (ADR-088): cada barrio tiene su `CierreDeCorte` (hora, fuente, provisional) y el corte pasa a `RESTABLECIDO` cuando todos están cerrados. Un cierre que sostienen solo vecinos es **provisional** y lo confirma el veedor; se reabre si un quórum mayor lo contradice dentro de 3 h. Un corte que nadie cierra pasa a `EXPIRADO` a las 72 h y uno publicado por error se **anula** (con motivo y auditoría). Ninguno de los dos entra al Índice.

**P: ¿Cómo se calcula el Índice de Cumplimiento?**
Por **par corte-barrio**: duración prometida (`fin_prometido − inicio`) y real (`cierre − inicio`). Se **suman** duraciones y el porcentaje es `min(100, prometida × 100 / real)` (100 si la real es 0). **No se promedian porcentajes** porque sobrepesarían los cortes cortos (ADR-022).
Declara su calidad: `porcentajeProvisional`, `cortesSinCierreConfirmado` y `cortesAnulados`; sin cierres reales dice «sin datos suficientes» **con cifras**, no un número inventado.

**P: ¿No hay un sesgo si los cortes largos nadie los cierra?**
Sí, es el **sesgo de supervivencia** (D14): los cortes más largos quedaban fuera del Índice y premiaban a quien deja cortes abiertos. Por eso existen `EXPIRADO` y la declaración de cortes sin cierre; no cuentan a favor ni en contra, se declaran.

**P: ¿Por qué no hay inteligencia artificial?**
ADR-025: plazos, y porque la extracción es **determinista** (expresiones regulares) y por tanto auditable y repetible. En un sistema que desmiente rumores, que no sea una caja negra es una virtud.

---

## 7. Ingesta de datos y ética

**P: ¿De dónde salen los avisos oficiales?**
De la **API REST de Acuacar** (`/wp-json/wp/v2/posts`), no de scraping de HTML (ADR-004), más fuentes RSS de prensa. En el repo hay **13 boletines reales** de respaldo (`ingesta-local/`). Modo `auto`: en vivo y, si falla, respaldo local; **nunca inventa uno**, y la lectura de respaldo no avanza la marca (si no, al volver la red se perdería el histórico).

**P: ¿Cómo es el pipeline?**
`PipelineOrquestador` → colectores (`AcuacarApiCollector`, `RssCollector`, `ColectorLocalDeBoletines`) → extracción determinista (`HeuristicaExtractor.extraerPorZonas`: un aviso por zona) → **`CompuertaDePublicacion`** → o publica o queda como propuesta pendiente con su `motivoDeRevision`.

**P: ¿Qué es la compuerta de publicación?**
Decide por aviso: confianza ≥ 0,85 (≥ 0,75 si es restablecimiento), ventana ≤ 72 h, inicio a ≤ 7 días, ≤ 40 barrios y sin nombres ambiguos. **La prensa siempre espera** revisión. «Una plataforma que desmiente rumores no puede publicar sin revisión» (ADR-028).

**P: ¿Cuáles son sus reglas de ética de datos?**
1. Respeta `robots.txt` siempre; sin disfrazar el `User-Agent`.
2. No se scrapea Facebook, Instagram ni X.
3. El colector se identifica (`User-Agent` con nombre del proyecto y correo de contacto).
4. **Nada llega al mapa público sin la frase exacta del boletín que lo respalde.**
5. Antes de afirmar que una fuente está bloqueada o disponible, se prueba con una petición real.

**P: ¿Qué límites tiene la extracción?**
Es heurística: la «confianza» es **estructural** (hay lista de barrios y horario), no una medida de acierto; la compuerta reduce el daño, no lo elimina. Solo casa barrios que existen en el catastro (urbanizaciones y conjuntos quedan sin reconocer), y los «sectores parciales» se publican como el barrio entero. Un «se aplaza» se reconoce pero **no anula solo**: decide el veedor.

**P: ¿Por qué no hay «cierres reales» desde los boletines?**
ADR-093: se revisó el histórico (352 boletines; en los 100 más recientes, 14 mencionan un restablecimiento y solo 2 enumeran barrios, y eran partes de avance). No hay con qué cerrar un corte barrio por barrio **sin inventar**, así que no se construyó.

---

## 8. Seguridad

**P: ¿Cómo autentican y autorizan?**
- **JWT HS256** firmado con `JWT_SECRET` (≥ 32 bytes), 8 h de vigencia; cada petición consulta en Redis si fue revocado.
- Roles del panel (`ADMIN`, `VEEDOR`, `OBSERVADOR`) con permisos ajustables por persona, y rol `VECINO` solo con su perfil. Cada método de `/api/veedor/**` lleva `@PreAuthorize` contra un permiso concreto.
- **Segundo factor TOTP** con antirreplay (un código no se usa dos veces en 2 min).
- Rutas **denegadas por defecto**: un endpoint nuevo no queda público por descuido.

**P: ¿Cómo protegen contra fuerza bruta?**
Defensa en profundidad: límite por IP (10 intentos / 5 min), **bloqueo por cuenta y dirección** (5 fallos en 15 min, sin bloquear al titular), tope global por cuenta (50 fallos) contra el ataque repartido, y un BCrypt de **tiempo constante** (400 ms mínimo en registros) para que el cronómetro no delate qué correos existen.

**P: ¿Cómo evitan la enumeración de usuarios?**
Registro uniforme: `202` exista o no el correo, con la misma duración mínima; mismo mensaje para clave mala y cuenta inexistente; las cuentas sintéticas y las invitadas sin clave **gastan el tiempo de un BCrypt**.

**P: ¿Cómo protegen las contraseñas y los enlaces de correo?**
BCrypt; política de 9 caracteres, una mayúscula y un signo (ADR-115). Los enlaces (verificar, invitar, restablecer): token aleatorio, **solo se guarda su hash**, un solo uso y el marcado es atómico. El vecino **no elige la clave al registrarse** sino al abrir el enlace, para evitar *account pre-hijacking* (hallazgo de la auditoría de F2).

**P: ¿Cómo identifican a quien reporta sin cuenta?**
El servidor emite un **token de dispositivo firmado** (`uuid.firma`, HMAC-SHA256) en `POST /api/dispositivos` (10 por hora por IP) y guarda solo su SHA-256. La `huella` que antes elegía el cliente se **eliminó** (ADR-090).

**P: ¿Qué hacen con las fotos de evidencia?**
Token de subida de **un solo uso** atado al reporte (vence en 10 min); solo JPEG/PNG verificando la **firma de bytes**; se recodifica la imagen (quita EXIF) y el nombre es un UUID; más de 25 megapíxeles se rechaza **sin decodificar** (una PNG pequeña podía declarar miles de millones de píxeles y tumbar la JVM); solo se sirve pública si el reporte está APROBADO. **La foto nunca vota.**

**P: ¿Qué cabeceras de seguridad usan?**
`Content-Security-Policy` estricta, `Referrer-Policy` (`no-referrer`; `same-origin` en las páginas de enlaces del correo, ADR-114), `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` y HSTS bajo HTTPS.

**P: ¿Cómo manejan los secretos?**
Nunca en el código: van en `.env` (ignorado por git) o se generan al arrancar. `JWT_SECRET` aleatorio por arranque en `docker`, **obligatorio** en `prod` (`ValidacionDeSecretos`, si falta no arranca). La clave del primer ADMIN se imprime **una sola vez** en el log. Gitleaks escanea el historial en CI. Al contenedor no entra el `.env` entero, solo una lista explícita de variables.

**P: ¿Qué pasó con las claves que estuvieron publicadas?**
Una clave de desarrollo y una de demostración estuvieron en un repo público; se consideran **expuestas y no se reutilizan**. No se reescribió el historial (obligaría a Yordy a volver a clonar) y se documentó. Es una respuesta honesta que demuestra madurez.

**P: ¿Qué riesgos aceptados tienen?**
Documentados en `docs/05` §5: PostgreSQL con `trust`, Mongo y Redis sin autenticación (solo `127.0.0.1`), TOTP en claro en Mongo, `IOT_KEY` compartida, y la deuda de la auditoría F6 (SSE sin tope por IP, endpoints de lectura sin límite propio, Trivy solo sobre el backend).

**P: ¿Hay análisis de dependencias?**
Sí: Trivy en CI (`contenedores-ci.yml`). Un CVE de `spring-webmvc` (XsltView) se **acepta con `.trivyignore` y fecha de revisión 2026-12-31**, porque el backend no tiene vistas (todos son `@RestController`), y se anota como deuda.

---

## 9. Simulación y pruebas de carga

**P: ¿Qué es la simulación y para qué sirve?**
Cómo decirlo: «Es un día entero de Cartagena en minutos: Acuacar anuncia cortes, cientos de vecinos reportan, el veedor modera y el sistema decide. Corre por la **API real** en una segunda instancia del backend. Y no solo muestra lo que pasa: al final de cada acto **comprueba** que pasó (aserciones contra la API), así que es también una **prueba de aceptación que corre en CI**.»

**P: ¿Cómo se aísla de la instancia real?**
| | Real | Simulación |
|---|---|---|
| Puerto | 8081 | 8082 |
| Mongo | `aguavigia` | `aguavigia_sim` |
| Redis | db 0 | db 1 |
| PostgreSQL | `aguavigia_analitica` | `aguavigia_sim_analitica` |
| Reloj | sistema | `RelojSimulado` |
| Boletines | los lee de Acuacar | los entrega el simulador |
| `/api/sim/**` | 404 | activo con `X-Sim-Key` |
El simulador **se niega** a trabajar si la base no acaba en `_sim` o si Redis es la db 0.

**P: ¿Cómo aceleran el tiempo?**
Porque el reloj es un **puerto** (`RelojPort`). En simulación se inyecta `RelojSimulado`, que se fija por `POST /api/sim/reloj`. El ejecutor lo re-fija cada 250 ms y **congela el cronómetro** mientras corre una acción (registrar 300 vecinos por HTTP tarda lo que tarda). Velocidades: x1, x10, **x60** (≈12 min, la de la demo) y **x300** (≈2,5 min, la de CI).
Es un buen ejemplo de por qué la Arquitectura Limpia sirve: acelerar el tiempo no toca ni una regla de negocio.

**P: ¿Qué hace el guion?**
`guion-completo.yaml` en actos: 300 vecinos se registran por HTTP con enlace del correo (Mailhog) y verifican barrio; boletín A de corte; boletín B de baja confianza que **no sale al mapa**; inicia la ventana (`SIN_SERVICIO`); reportes que cambian el estado (Albornoz); **6 anónimos desde una sola red que NO cambian nada** (Crespo); disputa con Acuacar (Manga); cierres provisionales; reapertura de un corte; anuncio y «se aplaza» y anulación; saltos de +7 h y +65 h; y al final el Índice (Manga: prometido 6 h, real ≈ 70 min). Unas 54 aserciones ⚠ (ADR-096).

**P: ¿Qué encontró la simulación?**
Dos **bugs de producción** que miles de pruebas unitarias no veían:
1. Un boletín con **ventana futura** (el caso normal) no llegaba nunca al mapa: caía en la cola de fallidos. Los 13 boletines locales son pasados, por eso nunca saltó.
2. El Índice **descartaba un corte expirado entero**, con las duraciones medidas de los barrios que sí se cerraron (`GET /api/cumplimiento/sectores/manga` daba 400).
Además: planificadores con bloqueo mínimo fijo y un `JwtProvider` que caducaba con el reloj acelerado (el simulador ahora renueva sesiones, como haría una persona).
Es tu mejor argumento de que la simulación no es decorativa.

**P: ¿Qué NO simula?**
Sensores IoT (construidos pero inactivos), el tope de avisos de 15 minutos y «redes distintas» (desde un solo equipo todo sale de la misma red; por eso `backend-sim` baja `redes-minimas` a 1, y se dice abiertamente).

**P: ¿La simulación puede dañar los datos reales?**
Hay varias barreras: dominio `sim.aguavigia.test` en todo lo creado; `reiniciar` valida base `_sim`, Redis db 1 y `modo=SIMULACION`, y espera el `+OK` del `SELECT` antes de un `FLUSHDB` (hubo un hallazgo donde `REDIS_DB=abc` habría vaciado la db 0; se corrigió); y `/api/sim/**` ni existe en la instancia real (404). Además, `sim.habilitada=true` **no arranca** si el modo no es `SIMULACION`.

**P: ¿Y la ruta que abre sesión de ADMIN sin segundo factor?**
`POST /api/sim/sesion-admin` es lo más sensible: solo existe en la simulación, exige `X-Sim-Key` (comparación en tiempo constante, ≥ 32 caracteres, generada por `preparar.mjs` en `.env`), audita `SESION_INICIADA` y la clave **no aparece en ningún log**.

**P: ¿Qué son los datos con volumen (ADR-111)?**
Un generador dentro del backend (`GenerarDatosSinteticosService`) que crea **reportes, dispositivos, cortes con cierres por barrio y bitácora** al azar pero con sentido: proporcionales a la población, con «barrios calientes», agrupados alrededor de los cortes, con picos de mañana y tarde, cada punto **dentro del polígono** de su barrio, y cortes que terminan antes, a tiempo, tarde, vencen o se anulan.
- **Reproducible:** `DATOS_SINTETICOS_SEMILLA` repite exactamente la corrida.
- **Declarado:** `sintetico: true`, origen `SINTETICO` (nunca `OFICIAL_ACUACAR`), y «(dato sintético)» en la bitácora.
- **Idempotente** y **solo en la simulación**.
- Demo: 60 000 reportes, 400 cortes, 9 000 dispositivos; en caliente con `simulador datos generar`.
- Pasamos de 30 000 a **300 cuentas sintéticas** porque las cuentas ni hacen falta para reportar.

**P: ¿Por qué generar datos dentro del backend y no con un script?**
Para que **pasen por el dominio** y el esquema no pueda divergir de lo que el sistema realmente escribe (mismo criterio que las cuentas sintéticas).

**P: ¿Cómo se declara lo sintético para no engañar?**
Es la regla 4 de ética de datos aplicada a lo inventado: la afirmación pública exacta es «cuentas sintéticas generadas por el sistema con las reglas de alta de un vecino», **nunca** «300 personas se registraron». Las sintéticas no pueden iniciar sesión (nadie conoce su clave; se tratan como un correo inexistente). `GET /api/sistema/modo` expone `REAL|SIMULACION` y el conteo para que la interfaz lo muestre.

**P: ¿Hicieron pruebas de carga? ¿Qué resultados?**
Sí, con **k6** (`scripts/carga/flujo-ciudadano.js`) en un proyecto Docker aislado, **nunca contra la instancia real**: 30 000 reportes en 60 s repartidos en 12 focos, **p95 de `POST /api/reportes` = 707 ms** (el requisito RNF002 pide < 1 s) y **0,05 % de errores**, todos *timeouts* del pool de Mongo.
Matices que debes decir: son cifras **de un PC compartido** (k6 y 12 contenedores en la misma máquina), no de un servidor; sirven para comparar contra sí mismas.

**P: ¿Por qué los 0,05 % de errores no se «arreglan» subiendo el pool?**
El pool de Mongo **falla rápido a propósito** (máx. 100 conexiones, espera de 2 s): bajo presión extrema devuelve un 503 rápido en vez de una cola que crece sin fin. Subirlo solo movería el cuello de botella a la base.

**P: Después de 29 333 reportes la carga no cambió ningún estado. ¿No es un fallo?**
Es lo correcto: desde ADR-090 el quórum exige composición (verificación o varias redes), y una ráfaga masiva **anónima desde una sola red** no mueve el mapa. La carga mide la ruta de escritura y recálculo; las transiciones de estado las prueba el guion del simulador.

**P: ¿Qué métricas de calibración tienen?**
`GET /api/veedor/sistema/metricas` (`VER_PANEL`): `cambiosDeEstado`, `quorumsRechazadosPorComposicion`, `reportesPorNivelDeVerificacion`, `tiempoHastaElCambioDeEstado`, `disputasAbiertas`, `fallosDeColectores`. Son contadores **por proceso**.
**Los umbrales no se ajustan todavía:** no hay datos reales; son valores iniciales configurables, y las métricas son lo que permitirá calibrarlos con evidencia.

---

## 10. Calidad: pruebas, CI y Git

**P: ¿Cómo prueban el backend?**
- **Unitarias (`*Test`, Surefire)** sin Docker, incluida la de **ArchUnit**.
- **Integración (`*IT`, Failsafe)** con **Testcontainers** (Mongo y PostgreSQL reales; exigen Docker).
- **JaCoCo** suma ambas y la build exige cobertura mínima.
- Orden de magnitud ⚠: ≈ 2 230 pruebas (1 842 unitarias y 389 de integración según `docs/10`, 2026-11-06). Cobertura ≈ 95 % de instrucciones (cifra del guion; confirmar).

**P: ¿Qué patrones de prueba destacarían?**
- **Tabla de verdad sin mocks** para el resolutor (función pura).
- **Prueba de paridad** Mongo vs. PostgreSQL.
- **Dos transacciones reales** sobre el mismo documento para el reintento.
- **Regla que muerde:** se comprobó que la regla ArchUnit del «único escritor» da 14 violaciones contra las clases con pruebas (es decir, detecta de verdad).
- Pruebas de resistencia: backend arranca sin PostgreSQL / con SQL deshabilitado.
- **Cada cambio de comportamiento con una prueba que falló antes** (ADR-097).

**P: ¿Qué CI tienen?**
GitHub Actions: `backend-ci`, `frontend-ci`, `contenedores-ci` (Trivy), `simulacion-ci` (el guion como prueba de aceptación), `escaneo-de-fugas` (gitleaks; en la revisión de F6: 470 commits, 0 hallazgos) y `autoria.yml` (verifica que no haya firmas de IA en commits).

**P: ¿Qué flujo de Git usan?**
**Gitflow** (desde 2026-10-20): `main` y `develop` protegidas, sin push directo; todo cambio entra por **PR con revisión, aprobación y CI en verde**; `feature/*` desde `develop`, `release/X.Y.Z` y `hotfix/X.Y.Z` con etiqueta `vX.Y.Z`. Conventional Commits en español, un commit por unidad de trabajo. Hubo un **hotfix 1.0.1** (enlaces del correo y política de clave).

**P: ¿Cómo documentan las decisiones?**
Con **ADR** (Architecture Decision Records) numerados en `docs/07`, cada uno con contexto, decisión, qué gana, qué pierde y cómo se revierte. La numeración llega al 115 (con huecos y algunos números reutilizados, explicado en la nota de `docs/07`). Cada ADR declara también sus **límites conocidos**, y las auditorías de seguridad y dominio de cada fase quedaron registradas con lo corregido y lo aceptado.

---

## 11. Infraestructura y operación

**P: ¿Cómo se levanta?**
Con `docker compose up -d --build`: no necesita Java, Node ni `.env` (ADR-086, ADR-094). Levanta Mongo (+ `mongo-init-replica`), Redis, PostgreSQL, Mailhog, el sembrador (211 barrios) y el backend. La API queda en `http://localhost:8081`. La simulación va con `--profile simulacion`.

**P: ¿Cómo arrancan sin `.env`?**
El backend **genera su secreto de sesión** y la clave del primer ADMIN (la imprime una sola vez en el log). Con `.env`, usa `VEEDOR_PASSWORD_HASH`. Es una decisión de usabilidad (ADR-086) con costo documentado: las sesiones no sobreviven a un reinicio.

**P: ¿Qué pasa con las «concesiones del entorno local»?**
Con Docker Desktop **todos los clientes llegan con la misma IP**, así que `redes-minimas=2` no se cumpliría nunca y el límite por IP sería global. Por eso el compose la baja a 1, y se **dice abiertamente**: es una concesión del entorno, no del producto (en producción haría falta un proxy de confianza).

**P: ¿Cómo monitorean el sistema?**
`/actuator/health/readiness`, métricas D37 para calibrar, y el estado de la copia en `/api/veedor/analitica/copia` y el vigilante en `/api/veedor/analitica/vigilancia`. El estado de PostgreSQL **no** entra al health a propósito, para que no marque `DOWN` todo.

---

## 12. Preguntas trampa (y cómo salir bien parado)

| Pregunta | Respuesta recomendada |
|---|---|
| ¿Es esto alta disponibilidad? | **No.** Mongo es un nodo; el replica set es solo para transacciones. |
| ¿Está en producción? | No, corre en local. Hay perfil `prod` y validaciones pensadas para ello, pero no hay despliegue. |
| ¿Los respaldos son automáticos? | No, hay scripts manuales y uno que verifica que el respaldo se restaura. |
| ¿Las cuentas sintéticas son personas? | No: son sintéticas, declaradas, sin titular y sin posibilidad de iniciar sesión. |
| ¿Por qué Mongo sin contraseña? | Riesgo aceptado: puerto solo en `127.0.0.1`. Habría que activar autenticación antes de exponerlo. |
| ¿Se puede falsificar un reporte? | Sí, con esfuerzo: la ubicación la declara el cliente. El sistema **sube el costo**, no lo impide: por eso el quórum exige composición y no se presenta como prueba de identidad. |
| ¿La «confianza» de la extracción es una probabilidad de acierto? | No, es estructural. La compuerta reduce el daño; el veedor decide el resto. |
| ¿Por qué no usan IA para leer los boletines? | Plazos y auditabilidad: la extracción determinista es repetible y explicable. |
| ¿Y si Acuacar cambia el formato? | La extracción fallaría a «propuesta pendiente» o a `documentos_fallidos` (se reintentan), y el veedor lo vería en la cola; nada se publica sin la frase del boletín. |
| ¿Por qué hay tantas clases? | Porque cada una tiene una sola responsabilidad. El costo es verbosidad; el beneficio, pruebas rápidas y cambios locales. |
| ¿Qué es lo que peor quedó? | Ser sinceros: `RecalcularSectorService` concentra mucho (candidato a dividirse), el recálculo carga todo el histórico del barrio (no es problema medido), y parte de la deuda de seguridad de F6 sigue abierta. |
| ¿Qué harían distinto? | Un PostgreSQL con PostGIS como única base si fuera producción; autenticación en Mongo/Redis; respaldos automáticos; y Mongo en tres nodos antes de poner un balanceador. |

---

## 13. Qué NO afirmar

- **No digas** «alta disponibilidad», «producción» ni «respaldos automáticos».
- **No digas** «microservicios» ni «monolito modular».
- **No digas** que los usuarios sintéticos son reales, ni «30 000» (son 300 desde ADR-111; el guion y algún texto antiguo aún dicen 30 000).
- **No digas** que ya probaron varias instancias a la vez, ni que reemplazaron Mongo por otra base.
- **No digas** que la «confianza» es una probabilidad, ni que el sistema «detecta fraude»: sube el costo de votar desde fuera, no lo impide.
- **No digas** «cero bugs»: la simulación encontró dos de producción (y esa es tu mejor historia).
- **No digas** que los sensores IoT funcionan: están construidos pero **inactivos**.
- **No cites cifras de pruebas o cobertura sin confirmarlas** (ver §14).

---

## 14. Cifras que debes confirmar el mismo día

Son las que cambian entre versiones; los documentos del repo no coinciden entre sí.

| Cifra | Dónde aparece | Cómo confirmarla |
|---|---|---|
| Número de pruebas | `docs/10` (1 842 + 389), el guion (1 619 + 389), `docs/09` (2 142) | `cd backend && ./mvnw verify` y leer el resumen de Surefire/Failsafe |
| Cobertura (≈ 95 %) | Guion de exposición | Informe de JaCoCo tras `./mvnw verify` (`backend/target/site/jacoco`) |
| Cuentas sintéticas (300) | `docs/03`, ADR-111 (300) vs. guion y ADR-094 (30 000) | Compass: conteo de `usuarios` con `datosDeDemostracion: true` |
| Operaciones de la API (91) | README | `backend/openapi.yaml` |
| Aserciones del guion (54) | ADR-096 | Salida de `simulador iniciar` |
| Barrios / cortes copiados (211 / 7) | Guion | Terminal «2 · PostgreSQL», tabla `analitica.copia` |
| p95 707 ms, 0,05 % errores | ADR-097 | Es una medición de 2026-10-06 en un PC compartido: cítala como tal |

---

## 15. Cómo repartir el tiempo si te dan pocos minutos

| Minutos | Qué contar |
|---|---|
| 2 | §0 (historia) + los tres almacenes + el límite honesto |
| 5 | + Arquitectura Limpia con el ejemplo del reporte + por qué Mongo / PostgreSQL / Redis |
| 8 | + Estado de un barrio con un solo resolutor + consenso con composición + simulación |
| 13-14 | El guion completo de `guion-completo-exposicion.md` y estas respuestas para el turno de preguntas |
