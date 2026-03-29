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

## 🏛️ Estructura Detallada de Entidades

### 1. Usuarios (`User`)
| Atributo | Tipo | Validación / Rango | Descripción |
| :--- | :--- | :--- | :--- |
| `username` | String | Unique, 3-20 chars | Nombre público del jugador. |
| `email` | String | Unique, Formato Email | Correo electrónico de autenticación. |
| `coins` | Int | $\ge 0$ | Balance de moneda virtual. |
| `state` | Enum | `User_States` | Estado de presencia (CONNECTED, IN_GAME, etc). |

### 2. Cartas y Rarezas (`Cards`)
Definimos la economía de cartas mediante el enumerado `Rarity`:
* **COMMON**: Alta frecuencia de aparición.
* **UNCOMMON / SPECIAL**: Probabilidad media.
* **EPIC / LEGENDARY**: Baja frecuencia, alto valor en juego.

### 3. Relaciones de Amistad (`Friendships`)
Se rigen por el enumerado `Friendship_States`:
* `PENDING`: Solicitud enviada, esperando respuesta del receptor.
* `FRIEND`: Vínculo bidireccional activo.
* `BLOCKED`: Relación restringida unilateralmente.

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