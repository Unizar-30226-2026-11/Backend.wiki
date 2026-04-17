# 🔴 2.2 Diccionario de Datos: Redis (Redis-OM)

A diferencia de PostgreSQL, Redis almacena la información en estructuras de objetos JSON optimizadas para el acceso en milisegundos. En esta sección se detallan los esquemas definidos mediante Redis-OM para gestionar el estado activo del juego.

---

## 🏠 Entidad: Lobby (lobby)
Representa las salas de espera antes de que comience una partida.

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| lobbyCode | String | **ID Único**. Código alfanumérico de acceso a la sala. |
| name | String | Nombre público de la sala. |
| hostId | String | ID del usuario (u_{id}) que ha creado la sala. |
| players | String[] | Lista de IDs de los jugadores presentes en el lobby. |
| maxPlayers | Number | Capacidad máxima de la sala (ej. 6). |
| engine | String | Modo de juego seleccionado (STANDARD o STELLA). |
| isPrivate | Boolean | Si la sala es privada (solo acceso por código) o pública. |
| status | String | Estado del lobby (waiting o started). |

---

## 🎮 Entidad: Game State (game_state)
Es la entidad más compleja. Almacena el estado completo de una partida en curso.

| Campo | Tipo | Notas de Estructura |
| :--- | :--- | :--- |
| lobbyCode | String | **ID Único**. Vincula el estado a una sala específica. |
| mode | String | Modo de juego activo (STANDARD o STELLA). |
| phase | String | Fase actual (ej. STORYTELLING, VOTING, SCORING, FINISHED). |
| status | String | Estado general del flujo de la partida. |
| players | String[] | Lista de IDs de los jugadores activos. |
| disconnectedPlayers | String[] | Lista de IDs de jugadores que han perdido la conexión temporalmente. |
| scores | String | **JSON:** Record<string, number>. Puntos acumulados de cada jugador. |
| hands | String | **JSON:** Record<string, number[]>. IDs de las cartas en la mano de cada jugador. |
| centralDeck | String | **JSON:** number[]. IDs de las cartas restantes por robar. |
| discardPile | String | **JSON:** number[]. IDs de las cartas ya jugadas/descartadas. |
| currentRound | String | **JSON:** Datos de la ronda activa (StandardRound o StellaRound). |
| isStarActive | Boolean | Indica si el Power-up de la estrella fugaz está en pantalla. |
| starExpiresAt | Number | Timestamp (milisegundos) de cuándo desaparece la estrella. |
| boardRegistry | String | **JSON:** Record<SquareID, PlayerID[]>. Registro de qué jugadores han pisado qué casillas especiales. |
| isMinigameActive | Boolean | Bloqueo que indica si hay un conflicto/duelo activo en el tablero. |
| activeConflict | String | **JSON:** { player1, player2, isDuel }. Datos de los jugadores enfrentados en el minijuego. |
| activeBoardId | Number | ID numérico del tablero visual que se está utilizando en la partida. |

---

## 🛒 Entidad: Daily Shop (daily-shop)
Almacena las ofertas generadas para la tienda personal de cada usuario.

| Campo | Tipo | Notas de Estructura |
| :--- | :--- | :--- |
| entityId | String | El ID sigue el patrón shop:{userId}. |
| singleCards | String | **JSON**: Lista de cartas individuales ofertadas. |
| cardPackOffer | String | **JSON**: Datos del sobre de cartas del día. |
| collectionOffer | String | **JSON**: Oferta de colección completa (si aplica). |
| boardOffer | String | **JSON**: Oferta de tablero (si aplica). |
| expiresAt | String | Fecha de caducidad en formato ISO para el cálculo del TTL. |

---

## 🔑 Entidad: User Session (user_session)
Mapa de referencia rápida para localizar a un jugador en el clúster de servidores.

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| userId | String | **ID Único**. ID del usuario (u_{id}). **Indexado**. |
| lobbyCode | String | Código de la sala donde el usuario está jugando actualmente. |

---

## ⚙️ Notas Técnicas sobre los Tipos
Debido a que Redis-OM tiene limitaciones con objetos anidados profundos, utilizamos **Serialización JSON** en los campos marcados como String (JSON) en las tablas anteriores. 

* **En Escritura:** Se aplica JSON.stringify() antes de guardar en el repositorio.
* **En Lectura:** Se aplica JSON.parse() para reconstruir el objeto o array original en TypeScript.