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
| **GET** | `/lobbies/:lobbyCode` | Obtiene la metadata de una sala específica. |
| **POST** | `/lobbies/:lobbyCode/join` | Solicita acceso y obtiene el token (ticket) para el WebSocket. |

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

Consulta los detalles estáticos antes de unirse.

* **Validación:** El código debe ser alfanumérico de 4 a 6 caracteres.

#### `POST /lobbies/:lobbyCode/join` *(Nuevo)*

El paso definitivo antes de conectar al juego. Valida si hay espacio y emite un pase de abordaje temporal.

* **Regla de Oro:** Si la sala no existe recibirás un **404 Not Found**. Si alcanzó su `maxPlayers`, recibirás un **403 Forbidden**.
* **Respuesta:** `200 OK` devolviendo un `wsToken` (JWT de corta duración).
```json
{
  "message": "Ticket de conexión WebSocket generado exitosamente.",
  "wsToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "lobbyCode": "QIXQ"
}
```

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

## 🔌 Transición a WebSockets (Handshake)

El flujo para entrar a una partida se divide en dos fases por motivos de seguridad:

1. **Obtener el Ticket (REST):** El cliente llama a `POST /lobbies/:lobbyCode/join`. Si la sala tiene espacio, la API devuelve un `wsToken`. Este token es un JWT firmado con una **vida útil muy corta** (ej. 2 minutos).
2. **Conexión Real (WebSocket):** El cliente inicia la conexión con el servidor de WebSockets adjuntando el `wsToken` (por ejemplo, en la query string `?token=...` o en el primer evento emitido). El servidor WS verifica la firma y conecta al usuario a la sala correspondiente.

> **Nota Técnica:** La API REST confirma la **existencia y capacidad** de la sala, pero la **presencia** real del jugador y el inicio de la partida se gestionan exclusivamente a través del servidor de WebSockets una vez validado el ticket.

---

### 💡 Tips para el Frontend

* **Búsqueda en Tiempo Real:** Puedes implementar un *debounce* en el input de búsqueda que apunte al parámetro `?search=` para filtrar la lista dinámicamente.
* **Manejo de Llenado:** Si recibes un error **403** al intentar hacer POST al endpoint de `join`, muestra un mensaje amigable indicando que "La sala se llenó mientras intentabas entrar".
* **Caducidad del Token:** Conéctate al WebSocket inmediatamente después de recibir el `wsToken`. Si el usuario tarda demasiado y el token expira, deberás volver a llamar al endpoint `join`.
* **Copiar Código:** Facilita un botón para copiar el `lobbyCode` al portapapeles, especialmente en salas privadas.