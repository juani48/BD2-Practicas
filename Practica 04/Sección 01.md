## 1 - ¿Qué tipo de base de datos es Redis? ¿En qué se diferencia de una base de datos relacional y de otras bases de datos NoSQL como MongoDB?
Redis es una base de datos NoSQL de tipo clave-valor en memoria.

|vs. Bases Relacionales (RDBMS)|vs. MongoDB|
|---|---|
|- Tablas con esquema fijo, filas y columnas  <br>- Lenguaje SQL  <br>- ACID fuerte (generalmente)  <br>- Almacenamiento en disco  <br>- Operaciones complejas (joins, agregaciones)|- Base de datos documental (BSON/JSON)  <br>- Consultas ricas por campos anidados  <br>- Índices secundarios  <br>- Almacenamiento en disco con caché en RAM  <br>- Escalado horizontal con sharding automático|
|Redis: sin esquema, comandos específicos, en RAM, ultra rápido, estructuras de datos avanzadas|Redis: clave-valor simple, operaciones por clave, en RAM, más rápido pero menos flexible en consultas|

## 2 - ¿Dónde almacena los datos Redis? ¿Qué implicancias tiene esto en términos de velocidad y de persistencia?
Redis almacena los datos principalmente en memoria RAM (aunque puede usar disco virtual si la RAM se agota, pero no es recomendado). Implicancias:
- Velocidad: Latencia en microsegundos, operaciones del orden de 100k-1M por segundo.
- Persistencia: Por defecto los datos son volátiles (se pierden al reiniciar). Redis ofrece mecanismos opcionales (RDB, AOF) para guardar datos en disco y recuperarlos.
## 3 - ¿Qué tipos de datos soporta Redis? Listar y describir brevemente cada uno.

| Tipo            | Descripción                                                                                      |
| --------------- | ------------------------------------------------------------------------------------------------ |
| **String**      | Valor binario seguro (texto, números, JSON, imágenes). Tamaño máx. 512 MB.                       |
| **Hash**        | Mapa de campos → valores (similar a objetos o registros).                                        |
| **List**        | Secuencia ordenada de strings (implementada como linked list). Útil para colas/pilas.            |
| **Set**         | Colección no ordenada de strings únicos. Soporta operaciones de conjuntos (unión, intersección). |
| **Sorted Set**  | Conjunto ordenado por un _score_ (número de punto flotante). Útil para rankings.                 |
| **Bitmap**      | Array de bits para operaciones a nivel de bit (contadores, analítica).                           |
| **HyperLogLog** | Estructura probabilística para contar elementos únicos con error pequeño (~0.81%).               |
| **Geospatial**  | Almacena coordenadas (longitud, latitud) y permite consultas por radio/distancia.                |
| **Stream**      | Log estructurado tipo _append-only_ para mensajería y eventos en tiempo real.                    |

## 4 - Enunciar las características principales de Redis.

- En memoria: Máxima velocidad de lectura/escritura.
- Estructuras de datos ricas: Más allá del simple string.
- Persistencia opcional: RDB (snapshots) y AOF (log de comandos).
- Alta disponibilidad: Replicación maestro-esclavo asíncrona + Sentinel para failover automático.
- Escalado horizontal: Cluster nativo con sharding automático.
- Operaciones atómicas: Cada comando es atómico; soporta transacciones (MULTI/EXEC) y Lua scripting.
- Publicación/Suscripción: Sistema de mensajería pub/sub en tiempo real.
- Expiración de claves: TTL (Time To Live) para datos temporales.
- Lua scripting: Ejecución de scripts embebidos en el servidor.

## 5 - Comparar Redis con los RDBMS: ¿en qué casos conviene usar Redis en lugar de una base de datos relacional y en cuáles no?
Redis es un almacén de datos en memoria, orientado a estructuras de datos (clave-valor, listas, conjuntos, etc.), mientras que los RDBMS (bases de datos relacionales como PostgreSQL, MySQL, Oracle) son sistemas basados en disco, con esquemas rígidos, soporte SQL, ACID y relaciones entre tablas.s

## 6 - ¿Redis tiene soporte para transacciones? ¿Cómo funcionan? ¿Qué garantías ofrecen y qué limitaciones tienen respecto de las transacciones ACID?
Sí tiene soporte. Funcionamiento:
```redis
MULTI            → inicia la transacción
SET clave1 valor1
INCR contador
GET clave2
EXEC             → ejecuta todos los comandos de forma atómica y secuencial
```
Garantías:
- Aislamiento (Serializable): Los comandos dentro de MULTI/EXEC se ejecutan sin interrupciones de otros clientes.    
- Atomicidad parcial: Si un comando falla por error de sintaxis, ninguno se ejecuta. Si falla en tiempo de ejecución (ej. INCR sobre string no numérico), los demás siguen ejecutándose (sin rollback).
    
Limitaciones:
- Atomicidad: Sin rollback (si un comando falla, los demás se ejecutan).
- Consistencia: El servidor garantiza consistencia estructural.
- Aislamiento: Serialiable (no hay intercalación).
- Durabilidad: Solo si se configura AOF con fsync=always (por defecto no).

Redis no soporta la sintaxis `ROLLBACK`. El enfoque es: "optimista y rápido", confiando en que los errores de lógica se eviten a nivel de aplicación.
## 7 - ¿Redis tiene persistencia? Describir los mecanismos disponibles (RDB y AOF) e indicar las diferencias entre ellos.
Sí, Redis dispone de mecanismos de persistencia para guardar los datos en disco y poder recuperarlos tras un reinicio o fallo. Los dos sistemas principales son RDB (Redis Database File) y AOF (Append Only File). A continuación se describen y se indican sus diferencias.

|Característica|**RDB** (Redis Database File)|**AOF** (Append Only File)|
|---|---|---|
|**Cómo funciona**|Snapshot completo de los datos a intervalos regulares (ej. cada 5 min)|Log append-only de cada comando de escritura|
|**Archivo**|`dump.rdb` (binario, compacto)|`appendonly.aof` (texto legible, redimensionable)|
|**Durabilidad**|Baja: se pierden cambios desde el último snapshot|Alta: configurable (fsync por segundo → pierde 1s; fsync cada comando → pierde 0)|
|**Tamaño**|Pequeño (comprimido)|Grande (puede crecer; soporta rewrite para compactar)|
|**Velocidad escritura**|Rápido (solo guarda snapshot periódico)|Más lento (cada escritura implica logueo)|
|**Velocidad recuperación**|Muy rápida (cargar un archivo)|Lenta (replay de todos los comandos)|
|**Configuración típica**|`save 900 1` (si hay 1 cambio en 900s)|`appendfsync everysec`|


## 8 - ¿Cuáles son los principales casos de uso de Redis en aplicaciones reales?

|Caso de uso|Estructura de Redis utilizada|Ejemplo concreto|
|---|---|---|
|**Caché de API/BBDD**|String + TTL|Almacenar resultados de consultas SQL pesadas durante 5 min|
|**Sesiones de usuario**|Hash (con expiración)|Guardar carrito, preferencias, autenticación|
|**Colas de mensajes**|List (LPUSH/RPOP) o Streams|Sistema de tareas asíncronas (procesamiento de emails)|
|**Notificaciones en tiempo real**|Pub/Sub|Chat en vivo, alertas de sistema|
|**Contadores y limitadores**|String (INCR) + TTL|"Me gusta", vistas de producto, rate limiting por IP|
|**Rankings**|Sorted Set|Top 10 jugadores, productos más vendidos por hora|
|**Geolocalización**|Geospatial (GEOADD, GEORADIUS)|Buscar restaurantes cercanos, drivers de Uber|
|**Bloqueo distribuido**|String con SETNX + TTL|Evitar ejecución concurrente de cron jobs en clúster|
|**Caché de objetos complejos**|Hash o JSON en String|Perfil de usuario serializado|
|**Historial de actividad**|Stream o List (LRANGE)|Últimas 50 acciones de un usuario|

Redis es una herramienta de propósito específico que complementa, no reemplaza, a las bases de datos relacionales o documentales.