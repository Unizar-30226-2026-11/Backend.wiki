# 📖 Diccionario de Datos y Estándares de Identificación

Este documento define la estructura, validaciones y semántica de todos los datos que fluyen a través de la API y se persisten en el ecosistema **PostgreSQL + Redis**.

---

## 🆔 Sistema de Identificadores (IDs con Prefijo)

Para mejorar la trazabilidad y evitar confusiones en los endpoints de la API, utilizamos **identificadores con prefijo obligatorio**. Aunque en la base de datos se almacenan como `Int`, la capa de servicio los transforma en `Strings` semánticos.

| Recurso | Prefijo | Ejemplo | Tabla Origen | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| **Usuario** | `u_` | `u_15` | `User` | Identificador único de cuenta de jugador. |
| **Colección** | `col_` | `col_5` | `Collection` | Referencia a un set o expansión de cartas. |
| **Carta (Definición)** | `c_` | `c_102` | `Cards` | ID de la carta base en el catálogo global. |
| **Carta (Instancia)** | `uc_` | `uc_501` | `UserCard` | Una carta específica en el inventario de un usuario. |
| **Mazo** | `d_` | `d_8` | `Deck` | Configuración de mazo guardada por el usuario. |
| **Partida** | `g_` | `g_2024` | `Games_log` | Registro histórico de una partida finalizada. |

### ✅ Reglas de Validación de IDs
Cualquier ID recibido por la API debe superar estas validaciones antes de tocar la lógica de negocio:
* **Regex de Seguridad (`ID_SAFE_REGEX`):** `/^[a-zA-Z0-9_]+$/` (Solo alfanuméricos y guion bajo).
* **Longitud:** Mínimo 3, máximo 30 caracteres.
* **Transformación:** Los servicios deben extraer la parte numérica (ej. de `u_15` a `15`) para las consultas en base de datos.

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