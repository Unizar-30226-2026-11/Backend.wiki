# 🎮 Salas de Juego (Lobbies)

El sistema de lobbies gestiona el **matchmaking** y la configuración de partidas previas a la comunicación en tiempo real. Actúan como el "punto de encuentro" donde se definen las reglas antes de saltar a la arena de juego.

## 🔐 Autenticación

Todas las rutas requieren un **Bearer Token** en el encabezado. El sistema identifica automáticamente al usuario como **Host** (si crea la sala) o **Guest** (si se une a una).

---

## 🛠 Referencia de la API

### Gestión de Salas

| Método | Endpoint | Descripción |
| --- | --- | --- |
| **GET** | `/lobbies` | Lista salas públicas con estado `waiting`. |
| **POST** | `/lobbies` | Crea una sala y genera un `lobbyCode` único. |
| **GET** | `/lobbies/:lobbyCode` | Obtiene la metadata para preparar la conexión WS. |

#### `GET /lobbies`

Filtra y encuentra partidas disponibles.

* **Query Params:** `?search=NombreDeSala` (Opcional).
* **Comportamiento:** Solo devuelve salas marcadas como `isPrivate: false` y que no estén llenas.

#### `POST /lobbies`

Configura los parámetros iniciales de la partida.

* **Body:**
```json
{
  "name": "Duelo de Titanes",
  "maxPlayers": 4,         // Rango permitido: 3 a 6
  "engine": "Stella",     // Opciones: "Classic" | "Stella"
  "isPrivate": false
}

```


* **Respuesta:** `201 Created` con el `lobbyCode` generado (ej. `B2X9`).

#### `GET /lobbies/:lobbyCode`

Consulta los detalles antes de unirse.

* **Validación:** El código debe ser alfanumérico de 4 a 6 caracteres.
* **Regla de Oro:** Si la sala alcanzó su `maxPlayers`, recibirás un **403 Forbidden**.

---

## ⚙️ Reglas de Negocio y Validación

### 1. Parámetros de Configuración

* **Capacidad Controlada:** El sistema rechaza cualquier valor fuera del rango **3 - 6 jugadores**. Esto garantiza un balance óptimo entre la duración de los turnos y la competitividad.
* **Motores de Juego:**
  * **Classic:** Reglas estándar del juego de cartas.
  * **Stella:** Modo alternativo con mecánicas modificadas.



### 2. El Sistema de `Lobby Codes`

Los códigos (ej. `QIXQ`) son la llave de acceso universal y pasan por el middleware `validateIdParam`:

* **Formato:** Mayúsculas alfanuméricas (4-6 caracteres).
* **Persistencia:** El código es válido mientras la sala esté en espera. Si la partida comienza o expira el tiempo de espera, el código se invalida.

### 3. Privacidad y Visibilidad

* **Salas Privadas:** Al marcar `isPrivate: true`, la sala se excluye del listado global (`GET /lobbies`). Solo se puede acceder mediante invitación directa compartiendo el código.

---

## 🔌 Transición a WebSockets

Una vez que el cliente obtiene una respuesta exitosa de la API REST, debe proceder al *handshake* de WebSockets.

> **Nota Técnica:** La API REST confirma la **existencia y capacidad** de la sala, pero la **presencia** real del jugador y el inicio de la partida se gestionan exclusivamente a través del servidor de WebSockets utilizando los detalles obtenidos en el endpoint `GET /lobbies/:lobbyCode`.

---

### 💡 Tips para el Frontend

* **Búsqueda en Tiempo Real:** Puedes implementar un *debounce* en el input de búsqueda que apunte al parámetro `?search=` para filtrar la lista dinámicamente.
* **Manejo de Llenado:** Si recibes un error **403** al intentar consultar una sala, muestra un mensaje amigable indicando que "La sala se llenó mientras intentabas entrar".
* **Copiar Código:** Facilita un botón para copiar el `lobbyCode` al portapapeles, especialmente en salas privadas.
