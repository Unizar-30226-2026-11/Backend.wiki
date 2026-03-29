# 📖 Diccionario de Datos y Estándares de Identificación

Este documento define la estructura, validaciones y semántica de todos los datos que fluyen a través de la API y se persisten en el ecosistema **PostgreSQL + Redis**.

---

## 🆔 Sistema de Identificadores (IDs con Prefijo)

Para mejorar la trazabilidad y evitar confusiones en los endpoints de la API, utilizamos **identificadores con prefijo obligatorio**. Aunque en la base de datos se almacenan como `Int`, la capa de servicio los transforma en `Strings` semánticos.

| Recurso | Prefijo | Ejemplo | Tabla Origen | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| **Usuario** | `u_` | `u_42` | `User` | ID único de cuenta de jugador. |
| **Colección** | `col_` | `col_5` | `Collection` | Set o expansión de cartas. |
| **Carta** | `c_` | `c_102` | `Cards` | ID de una carta del catálogo (usado también en inventarios). |
| **Mazo** | `d_` | `d_8` | `Deck` | Configuración de cartas guardada por el usuario. |
| **Solicitud** | `req_` | `req_1_2` | `Friendships` | ID compuesto: `req_{id_emisor}_{id_receptor}`. |

### ✅ Reglas de Validación
* **Seguridad de Caracteres (`ID_SAFE_REGEX`):** `/^[a-zA-Z0-9_]+$/`.
* **Manejo de Inventario:** Aunque internamente cada carta física tiene un `id_user_card`, la API comunica las posesiones usando el prefijo de carta genérica `c_` seguido de una `quantity` (cantidad), simplificando la vista para el frontend.
* **ID Compuesto de Amistad:** Las solicitudes se gestionan uniendo los IDs numéricos (ej. `req_1_2`), permitiendo identificar la relación sin necesidad de una clave primaria simple adicional.

---

## 🚀 Estrategia de Caché (Redis)

Utilizamos el patrón **Cache-Aside**. Debido a que los datos de las colecciones cambian con mucha menos frecuencia que los perfiles de usuario, aplicamos un **TTL extendido de 24 horas (86400s)**.

### Nomenclatura de Claves en Redis

| Recurso | Estructura de Clave | TTL | Servicio Responsable |
| :--- | :--- | :--- | :--- |
| **Perfil** | `cache:user:profile:u_{id}` | 1h | `UserService` |
| **Economía** | `cache:user:economy:u_{id}` | 1h | `UserService` |
| **Inventario** | `cache:user:cards:u_{id}` | 1h | `UserService` |
| **Mazos Usuario** | `cache:user:decks:u_{id}` | 1h | `UserService` |
| **Mazo Individual**| `cache:deck:d_{id}` | 1h | `UserService` |
| **Amigos** | `cache:friends:confirmed:u_{id}` | 1h | `FriendService` |
| **Pendientes** | `cache:friends:pending:u_{id}` | 1h | `FriendService` |
| **Todas las Cols** | `cache:collections:all` | **24h** | `CollectionService` |
| **Col. por ID** | `cache:collection:id:{id}` | **24h** | `CollectionService` |
| **Cartas de Col.** | `cache:collection:cards:{id}` | **24h** | `CollectionService` |

---

## 📊 Estructura de Datos y Enumerados

Esta sección detalla la organización lógica de la base de datos, definiendo los dominios de valores permitidos y la responsabilidad de cada tabla.

### 1. Tipos Enumerados (Enums)

Los enumerados restringen los valores de una columna a un conjunto predefinido, garantizando la integridad de los datos en toda la aplicación.

| Enum | Valores | Descripción |
| :--- | :--- | :--- |
| **`User_States`** | `DISCONNECTED`, `CONNECTED`, `UNKNOWN`, `IN_GAME` | Gestiona la presencia social y disponibilidad para emparejamiento. |
| **`Friendship_States`** | `PENDING`, `FRIEND`, `BLOCKED` | Define el ciclo de vida de una relación entre dos usuarios. |
| **`Rarity`** | `COMMON`, `UNCOMMON`, `SPECIAL`, `EPIC`, `LEGENDARY` | Determina el valor, escasez y probabilidad de aparición de las cartas. |

---

### 2. Definición de Modelos (Tablas)

#### 👤 Entidad: `User`
Es el núcleo del sistema. Almacena credenciales, progreso y balance económico.
* **Campos clave**: `coins` (moneda), `exp_level` (nivel actual), `progress_level` (progreso dentro del nivel actual).
* **Relaciones**: Posee cartas (`UserCard`), mazos (`Deck`), amigos (`Friendships`) y registros de partidas (`UserGameStats`).

#### 🃏 Entidad: `Cards`
Catálogo maestro de todas las cartas existentes en el juego.
* **Campos clave**: `title` (nombre único), `rarity` (clasificación).
* **Organización**: Cada carta pertenece obligatoriamente a una `Collection`.

#### 📦 Entidad: `Collection`
Agrupa cartas por sets o expansiones.
* **Campos clave**: `releaseDate` (fecha de salida), `description` (lore o info del set).
* **Lógica**: Se utiliza para filtrar el catálogo y gestionar desbloqueos masivos.

#### 🎒 Entidad: `UserCard` (Inventario)
Representa la propiedad de una carta. Es una tabla de intersección entre `User` y `Cards`.
* **Propósito**: Permite que un usuario tenga múltiples copias de una misma carta genérica. Cada copia tiene su propio `id_user_card`.
* **Optimización**: Incluye un `@@index([id_user])` para agilizar la carga del inventario.

#### 🗃️ Entidad: `Deck` & `DeckCard`
Gestiona la configuración de combate del jugador.
* **`Deck`**: Cabecera del mazo (nombre y dueño).
* **`DeckCard`**: Tabla intermedia que vincula el mazo con **instancias específicas** de `UserCard`.
* **Regla**: Un mazo no contiene "cartas abstractas", sino cartas reales del inventario del usuario.

#### 🤝 Entidad: `Friendships`
Tabla de relación autorreferenciada para la red social.
* **Estructura**: Usa una clave primaria compuesta `@@id([id_user_1, id_user_2])`.
* **Roles**: `user_1` es el iniciador (Enviadas) y `user_2` es el receptor (Recibidas).

#### 🎮 Entidad: `Games_log` & `UserGameStats`
Historial persistente de la actividad competitiva.
* **`Games_log`**: Datos globales de la sesión (duración, fecha).
* **`UserGameStats`**: Datos granulares por participante. Almacena `points` (puntuación obtenida) y `place` (posición en el podio: 1º, 2º...).
* **Estructura**: Clave compuesta `@@id([id_user, id_game])`.

---

## 🎮 Lógica de Juego (Lobbies)

A diferencia de los IDs persistentes, los **Códigos de Sala** son volátiles y están optimizados para la comunicación humana.

* **Formato:** Alfanumérico, siempre en Mayúsculas.
* **Longitud:** Entre 4 y 6 caracteres.
* **Validación (`LOBBY_CODE_REGEX`):** `/^[A-Z0-9]{4,6}$/`
* **Persistencia:** Estos códigos residen principalmente en **Redis** para permitir una búsqueda rápida durante el emparejamiento (Matchmaking).

---

## 🛡️ Integridad y Seguridad de Datos

1. **Borrado en Cascada:** La eliminación de un `User` implica la activación de una transacción que elimina sus `UserCards`, `Decks` y registros de `Friendships` para evitar huérfanos.
2. **Atomicidad:** Todas las operaciones de intercambio (compra de cartas, fin de partida) se ejecutan bajo `prisma.$transaction`.
3. **Consistencia de Caché:** Cualquier cambio en los atributos de este diccionario obliga a una llamada a `invalidateCache(key)` para asegurar que la capa de Redis no sirva datos obsoletos.


> **Nota de Mantenimiento:** Este diccionario es la "Única Fuente de Verdad" para los desarrolladores de Frontend y Backend. Cualquier cambio en los prefijos o longitudes debe comunicarse inmediatamente al equipo.