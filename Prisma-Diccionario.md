# 🐘 2.1 Diccionario de Datos: Prisma (PostgreSQL)

Este documento detalla el esquema relacional de nuestra base de datos PostgreSQL, gestionado a través de Prisma ORM. Esta capa actúa como nuestra **Fuente de la Verdad** (System of Record), garantizando la integridad referencial, la persistencia a largo plazo y la seguridad transaccional.

---

## 🏷️ Enumerados (Enums)

Para restringir los valores posibles y evitar errores de tipado, utilizamos los siguientes enumerados a nivel de base de datos:

* **User_States:** DISCONNECTED, CONNECTED, UNKNOWN, IN_GAME.
* **Friendship_States:** PENDING, FRIEND, BLOCKED.
* **Rarity:** COMMON, UNCOMMON, SPECIAL, EPIC, LEGENDARY.
* **Purchase_Type:** SINGLE_CARD, CARD_PACK, COLLECTION, BOARD.
* **Board_Type:** CLASSIC, NEON, STELLAR_GALAXY. *(Nota: Uso definido por el Frontend para lógicas visuales).*

---
## 👤 Módulo 1: Usuarios y Social

### Entidad: User
Almacena el perfil del jugador, su progreso y sus credenciales de acceso.

| Campo | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| id_user | Int | **PK**  @default(autoincrement) | Identificador principal numérico. |
| username | String | @unique | Nombre público del jugador. |
| email | String | @unique | Correo electrónico para el login. |
| password | String | - | Contraseña encriptada (Hash). |
| coins | Int | @default(0) | Monedas actuales (Economía). |
| exp_level | Int | @default(0) | Nivel de experiencia del jugador. |
| progress_level | Int | @default(0) | Progreso en el pase o temporada. |
| state | Enum | @default(UNKNOWN) | Estado de conexión para el sistema de presencia. |
| personal_state | String | Opcional | Mensaje de estado personalizado del usuario. |
| active_board_id | Int | **FK**  Opcional | ID del tablero (Board) que el usuario tiene equipado. |

### Entidad: Friendships
Gestiona el grafo social mediante una tabla intermedia con clave primaria compuesta.

| Campo | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| id_user_1 | Int | **PK  FK** | Usuario que envía o forma parte de la relación. |
| id_user_2 | Int | **PK  FK** | Usuario que recibe o forma parte de la relación. |
| state | Enum | Friendship_States | Estado actual (Pendiente, Amigos, Bloqueado). |
| beggining_date | DateTime | @default(now()) | Fecha en la que se creó la solicitud o amistad. |

---

## 📖 Módulo 2: Catálogo Base (Juego)

Estos datos son estáticos (solo los modifican los administradores mediante parches o seeds).

### Entidad: Collection
Agrupa cartas temáticas.

| Campo | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| id_collection | Int | **PK**  @default | Identificador de la colección. |
| name | String | @unique | Nombre público de la colección. |
| description | String | Opcional | Texto descriptivo o lore (historia). |
| releaseDate | DateTime| @default(now()) | Fecha de lanzamiento en el juego. |

### Entidad: Cards
Catálogo de cartas genéricas. Define el "molde" de la carta, no las copias físicas.

| Campo | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| id_card | Int | **PK**  @default | Identificador de la carta genérica. |
| title | String | @unique | Nombre o título de la ilustración. |
| rarity | Enum | @default(COMMON) | Rareza para las probabilidades de la tienda. |
| url_image | String | - | Ruta o URL al asset gráfico. |
| id_collection | Int | **FK** | Colección a la que pertenece. |

### Entidad: Board
Tableros cosméticos disponibles en el juego.

| Campo | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| id_board | Int | **PK**  @default | Identificador del tablero genérico. |
| name | String | @unique | Nombre del tablero. |
| description | String | - | Detalles visuales o temáticos. |
| price | Int | - | Coste en monedas en la tienda. |
| url_image | String | - | Asset principal del tablero. |

---

## 🎒 Módulo 3: Inventarios y Mazos

### Entidad: UserCard (Instancia Física)
Representa una **copia física exacta** de una carta que posee un usuario. Si un usuario tiene 3 copias de una misma carta, habrá 3 registros aquí.

| Campo | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| id_user_card | Int | **PK**  @default | Identificador de esta copia física concreta. |
| id_user | Int | **FK** | Dueño de la carta. |
| id_card | Int | **FK** | ID de la carta genérica (Cards) que representa. |

### Entidad: UserBoard
Registro de tableros desbloqueados por un jugador.

| Campo | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| id_user_board | Int | **PK**  @default | ID del registro. |
| id_user | Int | **FK** | Dueño del tablero. |
| id_board | Int | **FK** | ID del tablero genérico adquirido. |
| - | - | @unique | Restricción: Un usuario no puede tener el mismo tablero 2 veces. |

### Entidad: Deck y DeckCard
Un mazo contiene referencias directas a copias físicas del inventario del usuario (UserCard).

**Tabla: Deck**
| Campo | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| id_deck | Int | **PK**  @default | Identificador del mazo. |
| name | String | @default | Nombre personalizado ("Nuevo Mazo"). |
| id_user | Int | **FK** | Dueño del mazo. |

**Tabla: DeckCard (Intermedia)**
| Campo | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| id_deck | Int | **PK  FK** | Mazo al que pertenece la carta. |
| id_user_card | Int | **PK  FK** | Carta física (UserCard) introducida en el mazo. |

---

## 💸 Módulo 4: Economía y Auditoría

### Entidad: PurchaseHistory
Registro inmutable de transacciones para control antifraude.

| Campo | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| id_purchase | Int | **PK**  @default | Identificador del recibo. |
| id_user | Int | **FK** | Comprador. |
| purchase_type | Enum | Purchase_Type | Qué adquirió (Sobre, Carta suelta, Tablero...). |
| coins_spent | Int | - | Monedas descontadas en esta transacción. |
| purchased_at | DateTime| @default(now()) | Timestamp de la compra. |
| board_id | Int | **FK**  Opcional | Si compró un tablero, ID del mismo. |

### Entidad: PurchaseHistoryCard (Intermedia)
Permite auditar qué cartas exactas salieron en un sobre o colección adquirida en una transacción concreta.

| Campo | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| id_purchase | Int | **PK  FK** | ID del recibo (PurchaseHistory). |
| id_card | Int | **PK  FK** | ID genérico de la carta obtenida. |

---

## 🏆 Módulo 5: Historial de Partidas

Registra lo ocurrido tras destruir el estado efímero en Redis al terminar una partida.

### Entidad: Games_log
Metadatos globales de la partida jugada.

| Campo | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| id_game | Int | **PK**  @default | Identificador de la sesión de juego terminada. |
| duration | Int | - | Duración total en segundos o milisegundos. |
| beggining_date | DateTime| @default(now()) | Cuándo comenzó (o terminó) la partida. |

### Entidad: UserGameStats
Participación y resultados individuales de cada jugador en esa partida.

| Campo | Tipo | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| id_user | Int | **PK  FK** | Jugador que participó. |
| id_game | Int | **PK  FK** | Partida registrada en Games_log. |
| points | Int | - | Puntuación final obtenida en el juego. |
| place | Int | - | Puesto en el ranking final (1 = Ganador). |