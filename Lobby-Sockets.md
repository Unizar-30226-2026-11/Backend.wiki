# 🏠 Guía del Lobby — Creación, Gestión y Eventos en Tiempo Real

> **Audiencia:** Equipo de Frontend  
> **Servidor:** `http://localhost:3000`  
> **Requisito previo:** Todas las llamadas REST requieren `Authorization: Bearer <token_http>`. Todos los eventos Socket requieren un `wsToken` válido en el handshake.

---

## Índice

1. [Tipo LobbyState](#1-tipo-lobbystate)
2. [Flujo completo: crear y unirse a un lobby](#2-flujo-completo-crear-y-unirse-a-un-lobby)
3. [API REST — Endpoints del Lobby](#3-api-rest--endpoints-del-lobby)
4. [Eventos Socket — Cliente → Servidor](#4-eventos-socket--cliente--servidor)
5. [Eventos Socket — Servidor → Cliente](#5-eventos-socket--servidor--cliente)
6. [Reglas de negocio importantes](#6-reglas-de-negocio-importantes)
7. [Diagramas de flujo](#7-diagramas-de-flujo)
8. [Checklist de integración](#8-checklist-de-integración)

---

## 1. Tipo LobbyState

Este es el objeto que representa el estado de una sala. Lo recibirás en casi todos los eventos relacionados con el lobby.

```ts
interface LobbyState {
  lobbyCode: string;       // Código único de 4 caracteres alfanuméricos (ej: "A1B2")
  hostId: string;          // userId del jugador que creó la sala
  name: string;            // Nombre visible de la sala
  maxPlayers: number;      // Máximo de jugadores permitidos (3–6)
  engine: 'STANDARD' | 'STELLA'; // Modo de juego
  isPrivate: boolean;      // true = solo por código; false = aparece en el buscador
  status: 'waiting' | 'playing'; // Estado actual de la sala
  players: string[];       // Array de userIds de los jugadores en la sala
}
```

> 💡 El array `players` contiene **userIds**, no usernames. Para mostrar los nombres, el frontend deberá mapearlos contra los datos de usuario que ya tenga cargados.

---

## 2. Flujo completo: crear y unirse a un lobby

### Ruta A — El jugador crea una sala nueva

```
1. POST /api/lobbies          → Crea la sala en Redis, devuelve { lobby, lobbyCode }
2. POST /api/lobbies/:code/join → Genera el wsToken con el lobbyCode codificado
3. io.connect({ auth: wsToken }) → Conecta el socket (el lobbyCode viene en el JWT)
4. socket.emit('client:lobby:join') → Entra oficialmente en la room del lobby
5. Escuchar server:lobby:state_updated → El servidor confirma el estado actual
```

### Ruta B — El jugador se une a una sala existente (por código o buscador)

```
1. GET /api/lobbies           → Lista salas públicas (buscador)
         o
   GET /api/lobbies/:code     → Comprueba que la sala existe y tiene hueco
2. POST /api/lobbies/:code/join → Genera el wsToken con el lobbyCode
3. io.connect({ auth: wsToken }) → Conecta el socket
4. socket.emit('client:lobby:join') → Entra en la room del lobby
5. Escuchar server:lobby:state_updated → Recibe el estado con todos los jugadores
```

### Ruta C — El jugador regresa a una sala activa (reconexión)

```
1. POST /auth/refresh-session → Devuelve { wsToken, lobbyCode, activeSession: true }
2. io.connect({ auth: wsToken }) → El servidor detecta lobbyCode en el JWT
3. [Automático] server:lobby:recovered → Recibe el estado del lobby
4. [Automático] server:lobby:state_updated → El resto de la sala es notificado
   (No es necesario emitir client:lobby:join)
```

---

## 3. API REST — Endpoints del Lobby

> ⚠️ Todos los endpoints requieren el header `Authorization: Bearer <token_http>`. Este es el token HTTP de la sesión, **no** el `wsToken`.

---

### `POST /api/lobbies` — Crear una sala

Crea una nueva sala en Redis. El jugador que llama a este endpoint se convierte automáticamente en el **host** y es el primer jugador del array `players`.

**Request body:**
```json
{
  "name": "Mi Super Partida",
  "maxPlayers": 4,
  "engine": "STANDARD",
  "isPrivate": false
}
```

| Campo        | Tipo      | Obligatorio | Restricciones                        |
|--------------|-----------|-------------|--------------------------------------|
| `name`       | `string`  | ✅          | Nombre visible de la sala            |
| `maxPlayers` | `number`  | ✅          | Entre 3 y 6                          |
| `engine`     | `string`  | ✅          | `"STANDARD"` o `"STELLA"`           |
| `isPrivate`  | `boolean` | ✅          | `false` = aparece en el buscador     |

**Respuesta exitosa (201):**
```json
{
  "message": "Sala creada exitosamente. Listo para conexión WebSocket.",
  "lobby": {
    "lobbyCode": "A1B2",
    "hostId": "u_abc123",
    "name": "Mi Super Partida",
    "maxPlayers": 4,
    "engine": "STANDARD",
    "isPrivate": false,
    "status": "waiting",
    "players": ["u_abc123"]
  }
}
```

> ⚠️ Crear la sala **no conecta el socket**. Después de este paso debes llamar a `POST /api/lobbies/:code/join` para obtener el `wsToken` y luego abrir el socket.

---

### `GET /api/lobbies` — Listar salas públicas

Devuelve todas las salas públicas con `status: 'waiting'`.

**Query params opcionales:**

| Parámetro | Tipo     | Descripción                         |
|-----------|----------|-------------------------------------|
| `search`  | `string` | Filtra por nombre (búsqueda parcial)|

**Ejemplo:**
```
GET /api/lobbies?search=novatos
```

**Respuesta (200):**
```json
{
  "lobbies": [
    {
      "lobbyCode": "A1B2",
      "name": "Sala de Novatos",
      "hostId": "u_111",
      "players": ["u_111", "u_222"],
      "maxPlayers": 4,
      "engine": "STANDARD",
      "isPrivate": false,
      "status": "waiting"
    }
  ]
}
```

> 💡 Para mostrar el número de jugadores actuales usa `players.length`. Para mostrar si la sala está disponible comprueba `status === 'waiting'` y `players.length < maxPlayers`.

---

### `GET /api/lobbies/:lobbyCode` — Obtener sala por código

Útil para validar que una sala existe antes de unirse (ej: el jugador escribe el código manualmente).

**Parámetro de ruta:** `lobbyCode` — Código alfanumérico de 4 caracteres (ej: `A1B2`)

**Respuesta (200):**
```json
{
  "message": "Sala encontrada.",
  "lobby": {
    "lobbyCode": "A1B2",
    "name": "Sala de Novatos",
    "hostId": "u_111",
    "players": ["u_111", "u_222"],
    "maxPlayers": 4,
    "engine": "STANDARD",
    "isPrivate": false,
    "status": "waiting"
  }
}
```

**Errores posibles:**

| Código HTTP | Motivo                            |
|-------------|-----------------------------------|
| 404         | La sala no existe o ya terminó    |
| 400         | Formato de código inválido        |

---

### `POST /api/lobbies/:lobbyCode/join` — Unirse y obtener wsToken

Este es el endpoint **clave** del flujo. Valida que la sala existe y tiene hueco, guarda la sesión del jugador en Redis, y genera el `wsToken` necesario para abrir el socket.

**Parámetro de ruta:** `lobbyCode`

**Respuesta (200):**
```json
{
  "message": "Ticket de conexión WebSocket generado exitosamente.",
  "wsToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "lobbyCode": "A1B2"
}
```

**Errores posibles:**

| Código HTTP | Motivo                            |
|-------------|-----------------------------------|
| 404         | La sala no existe                 |
| 403         | La sala está llena                |
| 400         | Formato de código inválido        |
| 500         | Error interno                     |

> ⚠️ El `wsToken` devuelto aquí **ya incluye el `lobbyCode` codificado**. Úsalo directamente en el handshake. Caduca en 2 minutos.

---

## 4. Eventos Socket — Cliente → Servidor

Una vez conectado el socket (con el `wsToken` que incluye el `lobbyCode`), el cliente puede emitir los siguientes eventos relacionados con el lobby.

---

### `client:lobby:join`

El jugador confirma su entrada en la sala de espera. Activa la room de Socket.IO del lobby.

**Cuándo emitirlo:** Justo después del evento `connect`, si NO viene de una reconexión automática.

```ts
socket.emit('client:lobby:join');
// No requiere payload
```

**Efectos en el servidor:**
1. Llama a `LobbyService.joinLobby(lobbyCode, userId)` — añade al jugador en Redis si no estaba
2. Une el socket a la room del `lobbyCode`: `socket.join(lobbyCode)`
3. Emite `lobby:player_joined` al **resto** de la sala
4. Emite `server:lobby:state_updated` a **toda** la sala (incluido el nuevo jugador)

**Respuesta esperada:**
- `server:lobby:state_updated` — llega a toda la sala con el estado actualizado

**Errores posibles:**
- `server:error` con `message: 'LOBBY_FULL'` — si la sala ya está llena
- `server:error` con `message: 'LOBBY_NOT_FOUND'` — si la sala ya no existe en Redis

---

### `client:lobby:leave`

El jugador abandona el lobby **voluntariamente** (botón de salir).

**Cuándo emitirlo:** Cuando el usuario pulsa "Salir de la sala" de forma consciente.

```ts
socket.emit('client:lobby:leave');
// No requiere payload
```

**Efectos en el servidor:**
1. Llama a `LobbyService.leaveLobby(lobbyCode, userId)` — elimina al jugador de Redis
2. Saca el socket de la room del lobby: `socket.leave(lobbyCode)`
3. Limpia `socket.data.lobbyCode` (por si el socket se reutiliza)
4. Emite `lobby:player_left` al **resto** de la sala
5. Si quedan jugadores: emite `server:lobby:state_updated` a toda la sala

> ⚠️ A diferencia de un `disconnect` accidental, este evento **sí modifica Redis**. Si el jugador se desconecta accidentalmente (F5/red), el servidor también ejecuta `leaveLobby`, pero el sistema de reconexión lo readmite automáticamente al volver.

---

### `client:lobby:start`

El host solicita iniciar la partida.

**Cuándo emitirlo:** El host pulsa "Iniciar partida".

```ts
socket.emit('client:lobby:start');
// No requiere payload obligatorio

// Opcional: activar modo especial de cartas
socket.emit('client:lobby:start', { useDynamicPool: true });
```

**Payload opcional:**
```ts
{
  useDynamicPool?: boolean;  // Por defecto: true
}
```

**Validaciones del servidor (antes de iniciar):**
1. Solo el `hostId` puede emitir este evento — si otro jugador lo intenta, recibe `server:error`
2. Debe haber un mínimo de **4 jugadores** (`LOBBY_MIN_PLAYERS`) en la sala

**Respuesta si se cumplen las validaciones (éxito):**
- `server:game:started` → a toda la sala (estado público inicial del juego)
- `server:game:private_hand` → a cada jugador individualmente en su room privada (`userId`)
- `game:started` → evento adicional de arranque a toda la sala

**Respuesta en caso de error:**
```ts
// Solo el host lo recibe:
socket.on('server:error', ({ message }) => {
  // Posibles mensajes:
  // 'Solo el líder puede empezar la partida.'
  // 'Se requieren al menos 4 jugadores para iniciar.'
  // 'La sala no existe o ha expirado.'
});
```

---

## 5. Eventos Socket — Servidor → Cliente

---

### `server:lobby:state_updated`

El evento más importante del lobby. Llega **siempre que el estado cambia**: alguien entra, alguien sale, o hay una reconexión.

**Destino:** Room `lobbyCode` — todos los jugadores de la sala

```ts
type LobbyState = {
  lobbyCode: string;
  hostId: string;
  name: string;
  maxPlayers: number;
  engine: 'STANDARD' | 'STELLA';
  isPrivate: boolean;
  status: 'waiting' | 'playing';
  players: string[];       // Array de userIds
}
```

```ts
socket.on('server:lobby:state_updated', (lobby: LobbyState) => {
  updatePlayerList(lobby.players);

  // Mostrar botón "Iniciar" solo si:
  const canStart =
    lobby.players.length >= 4 &&
    lobby.hostId === myUserId &&
    lobby.status === 'waiting';

  setStartButtonVisible(canStart);
});
```

> 💡 Este evento envía el estado **completo** de la sala. Úsalo como la única fuente de verdad para renderizar la sala de espera. No guardes estados parciales.

---

### `server:lobby:recovered`

Reconexión: el jugador vuelve a conectarse y estaba en un lobby (sin partida activa).

**Destino:** Room `userId` — solo el jugador que se reconecta

```ts
{
  lobbyCode: string;
  lobby: LobbyState;
}
```

```ts
socket.on('server:lobby:recovered', ({ lobbyCode, lobby }) => {
  setCurrentLobby(lobbyCode);
  renderLobbyScreen(lobby);
  // server:lobby:state_updated llegará inmediatamente después a toda la sala
});
```

---

### `server:lobby:player_reconnected`

Un jugador que estaba desconectado ha vuelto. Lo reciben los **demás** jugadores de la sala.

**Destino:** Room `lobbyCode` (excluyendo al reconectado)

```ts
{
  user: string;     // username del jugador reconectado
  message: string;  // "jugador1 se ha reconectado a la sala."
}
```

```ts
socket.on('server:lobby:player_reconnected', ({ user, message }) => {
  showToast(message);
  // El estado actualizado llegará en server:lobby:state_updated
});
```

---

### `lobby:player_joined`

Un jugador nuevo ha entrado en la sala (no reconexión, sino entrada nueva).  
**Destino:** Room `lobbyCode` — excluyendo al jugador que acaba de entrar

```ts
{
  user: string;     // username
  message: string;  // "jugador1 se ha unido a la sala."
}
```

```ts
socket.on('lobby:player_joined', ({ user, message }) => {
  showToast(message);
  // Actualizar la lista de jugadores con el siguiente server:lobby:state_updated
});
```

---

### `lobby:player_left`

Un jugador ha salido o se ha desconectado.  
**Destino:** Room `lobbyCode` — los jugadores que quedan

```ts
{
  user: string;     // username
  message: string;  // "jugador1 se ha desconectado de la sala." o "...ha abandonado la sala."
}
```

```ts
socket.on('lobby:player_left', ({ user, message }) => {
  showToast(message);
  // El estado actualizado llega en server:lobby:state_updated
});
```

> 💡 Tanto la desconexión accidental como la salida voluntaria emiten este evento. El mensaje del campo `message` varía ligeramente entre los dos casos.

---

### `server:error`

Error de validación o lógica de negocio relacionado con el lobby.  
**Destino:** Solo el socket que causó el error

```ts
{
  message: string;
  code?: string;
}
```

```ts
socket.on('server:error', ({ message }) => {
  showErrorToast(message);
});
```

**Errores típicos del lobby:**

| Mensaje                                          | Causa                                           |
|--------------------------------------------------|-------------------------------------------------|
| `'LOBBY_NOT_FOUND'`                              | La sala ya no existe en Redis                   |
| `'LOBBY_FULL'`                                   | La sala está al máximo de jugadores             |
| `'Solo el líder puede empezar la partida.'`      | Un no-host intentó emitir `client:lobby:start`  |
| `'Se requieren al menos 4 jugadores para iniciar.'` | Menos de 4 jugadores al iniciar              |
| `'Error al salir del lobby: ...'`                | Error interno al procesar `client:lobby:leave`  |

---

### `server:game:started` (arranque de partida)

La partida ha comenzado. El lobby pasa a `status: 'playing'`. El frontend debe navegar al tablero de juego.

**Destino:** Room `lobbyCode`

```ts
{
  message: string;       // '¡La partida ha comenzado!'
  state: PublicGameState;
}
```

```ts
socket.on('server:game:started', ({ state }) => {
  navigateToGameBoard(state);
  // Inmediatamente después llegará server:game:private_hand con tu mano de cartas
});
```

> Ver la documentación de juego (`sockets_juego.md`) para la definición completa de `PublicGameState`.

---

### `server:game:private_hand`

La mano **privada** de cada jugador. Llega inmediatamente tras `server:game:started`.

**Destino:** Room `userId` — solo ese jugador

```ts
{ hand: number[] }   // Array de IDs de cartas
```

```ts
socket.on('server:game:private_hand', ({ hand }) => {
  renderMyHand(hand);
});
```

---

### `server:force_disconnect`

El servidor ha detectado que este usuario abrió otra pestaña con el mismo lobby. La sesión antigua (esta) es desconectada.

**Destino:** Room `userId` del socket antiguo

```ts
{ message: string }
```

```ts
// ⚠️ Registrar SIEMPRE como primer listener
socket.on('server:force_disconnect', ({ message }) => {
  alert(message);
  socket.disconnect();
  redirectToHome();
});
```

---

## 6. Reglas de negocio importantes

### El host

- El **primer jugador** en crear la sala es el host (`hostId`).
- Solo el host puede emitir `client:lobby:start`.
- El botón de inicio solo debe ser visible si `lobby.hostId === myUserId`.
- Si el host se desconecta, la lógica actual **no transfiere el host** — la sala permanece tal cual hasta que el host vuelva o todos se vayan.

### Límites de jugadores

- **Mínimo para iniciar:** 4 jugadores (`LOBBY_MIN_PLAYERS`)
- **Máximo por sala:** El que se configuró en `maxPlayers` al crear (3–6)
- Si la sala llega al máximo, `client:lobby:join` falla con `LOBBY_FULL`

### Persistencia en Redis

- Las salas viven **solo en Redis** (no en la base de datos relacional).
- Si todos los jugadores abandonan la sala, **la sala se borra automáticamente** de Redis.
- Si la sala queda en `status: 'playing'` (la partida comenzó), los datos de la sala en Redis persisten mientras dure la partida.

### Código de sala

- El `lobbyCode` es alfanumérico, de **4 caracteres** (ej: `A1B2`, `QIXQ`).
- Se genera aleatoriamente al crear la sala.
- Es el identificador único para la room de Socket.IO, Redis y la URL de la sala.

---

## 7. Diagramas de flujo

### Crear sala y conectarse

```
Frontend                              Backend (REST)           Backend (Socket)
   │                                       │                        │
   │── POST /api/lobbies ─────────────────►│                        │
   │◄─ { lobby, lobbyCode: "A1B2" } ───────│                        │
   │                                       │                        │
   │── POST /api/lobbies/A1B2/join ───────►│                        │
   │◄─ { wsToken, lobbyCode: "A1B2" } ─────│                        │
   │                                       │                        │
   │── io.connect({ auth: wsToken }) ──────────────────────────────►│
   │◄─ 'connect' ──────────────────────────────────────────────────│
   │                                       │                        │   socket.join(userId)
   │── emit('client:lobby:join') ──────────────────────────────────►│
   │                                       │                        │   LobbyService.joinLobby()
   │                                       │                        │   socket.join('A1B2')
   │◄─ server:lobby:state_updated (a toda la sala) ─────────────────│
```

### Otro jugador se une a la sala existente

```
Jugador2                              Backend
   │                                     │
   │── GET /api/lobbies/A1B2 ───────────►│  Verifica que existe y tiene hueco
   │◄─ { lobby } ───────────────────────│
   │                                     │
   │── POST /api/lobbies/A1B2/join ─────►│  Genera wsToken con lobbyCode
   │◄─ { wsToken } ─────────────────────│
   │                                     │
   │── io.connect({ auth: wsToken }) ───►│
   │◄─ 'connect' ────────────────────────│
   │                                     │
   │── emit('client:lobby:join') ───────►│
   │                              lobby:player_joined ──────► Jugador1
   │◄─ server:lobby:state_updated ──────│◄────────────────── (a toda la sala)
```

### Host inicia la partida

```
Host                                  Backend                 Jugadores
  │                                      │                       │
  │── emit('client:lobby:start') ───────►│                       │
  │                                      │  Valida host + min 4  │
  │                                      │  GameService.init()   │
  │◄─ server:game:started ───────────────┼──────────────────────►│
  │◄─ server:game:private_hand ──────────│   (room userId)       │
  │      (tu mano privada)               │◄──────────────────────┘ (cada jugador recibe la suya)
  │                                      │
  │  [Navegar al tablero de juego]
```

---

## 8. Checklist de integración

```
☐ Llamar a POST /api/lobbies para crear. Guardar { lobbyCode } de la respuesta.
☐ Llamar a POST /api/lobbies/:code/join para obtener el wsToken ANTES de abrir el socket.
☐ Registrar server:force_disconnect como PRIMER listener del socket.
☐ Emitir client:lobby:join tras el evento 'connect' (solo si no hay reconexión automática).
☐ Usar server:lobby:state_updated como única fuente de verdad para actualizar la UI.
☐ Mostrar el botón "Iniciar" SOLO si: players.length >= 4 Y hostId === myUserId.
☐ Emitir client:lobby:leave cuando el usuario salga voluntariamente.
☐ Manejar server:error para mostrar mensajes LOBBY_FULL y validaciones del host.
☐ Navegar al tablero al recibir server:game:started.
☐ Actualizar la mano al recibir server:game:private_hand (puede llegar en cualquier momento).
```

---

## Referencia rápida de eventos del lobby

### Cliente → Servidor

| Evento                | Payload          | Cuándo                                |
|-----------------------|------------------|---------------------------------------|
| `client:lobby:join`   | _(ninguno)_      | Tras conectar (entrada nueva)         |
| `client:lobby:leave`  | _(ninguno)_      | El usuario pulsa "Salir"              |
| `client:lobby:start`  | `{ useDynamicPool?: boolean }` | El host inicia la partida |

### Servidor → Cliente

| Evento                             | Destino          | Cuándo                                          |
|------------------------------------|------------------|-------------------------------------------------|
| `server:lobby:state_updated`       | Room `lobbyCode` | Siempre que el estado del lobby cambia          |
| `server:lobby:recovered`           | Room `userId`    | El jugador se reconecta al lobby                |
| `server:lobby:player_reconnected`  | Room `lobbyCode` | Otro jugador se ha reconectado (para los demás) |
| `lobby:player_joined`              | Room `lobbyCode` | Alguien entra (para los demás)                  |
| `lobby:player_left`                | Room `lobbyCode` | Alguien sale o se desconecta (para los demás)   |
| `server:game:started`              | Room `lobbyCode` | La partida comienza                             |
| `server:game:private_hand`         | Room `userId`    | Tu mano de cartas al inicio de la partida       |
| `server:force_disconnect`          | Room `userId`    | Misma cuenta abierta en otra pestaña            |
| `server:error`                     | Solo el emisor   | Error de validación o lógica                    |

---

*Generado a partir del código fuente el 2026-04-16. Para la gestión de la conexión WebSocket (autenticación, reconexión, sesión) ver `sockets_conexion_auth_reconexion_sesion.md`.*
