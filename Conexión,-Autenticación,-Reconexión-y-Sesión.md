# 🔌 Guía de Sockets — Conexión, Autenticación, Reconexión y Sesión

> **Audiencia:** Equipo de Frontend  
> **Stack:** Socket.IO · JWT · Redis · BullMQ  
> **Servidor:** `http://localhost:3000`  
> **Namespace:** `/` (default, único)

---

## Índice

1. [Visión General del Flujo](#1-visión-general-del-flujo)
2. [Paso previo: Obtener el wsToken](#2-paso-previo-obtener-el-wstoken)
3. [Conexión](#3-conexión)
4. [Autenticación](#4-autenticación)
5. [Qué ocurre en el servidor al conectarse](#5-qué-ocurre-en-el-servidor-al-conectarse)
6. [Sesión: Sala personal y lobbies](#6-sesión-sala-personal-y-lobbies)
7. [Desconexión](#7-desconexión)
8. [Reconexión](#8-reconexión)
9. [Control multipestaña](#9-control-multipestaña)
10. [Referencia de eventos — Conexión y Sesión](#10-referencia-de-eventos--conexión-y-sesión)
11. [Diagramas de flujo](#11-diagramas-de-flujo)
12. [Checklist de integración](#12-checklist-de-integración)
13. [Errores comunes y cómo manejarlos](#13-errores-comunes-y-cómo-manejarlos)

---

## 1. Visión General del Flujo

```
 Frontend                           Backend
    │                                  │
    │  1. POST /auth/login  ─────────► │  Devuelve { token, user }
    │  2. POST /auth/refresh-session ► │  Devuelve { wsToken, lobbyCode, activeSession }
    │                                  │
    │  3. io('...', { auth: { token: wsToken } })
    │ ────────────────────────────────►│
    │                                  │  Middleware: authenticateSocket()
    │                                  │  → Valida JWT
    │                                  │  → Inyecta socket.user { id, username }
    │                                  │  → Inyecta socket.data { lobbyCode? }
    │                                  │
    │  4. Evento 'connect' (éxito)     │
    │ ◄────────────────────────────────│
    │                                  │  • Detecta multipestaña
    │                                  │  • Une a sala personal (userId)
    │                                  │  • Auto-reconexión si hay lobbyCode en JWT
    │                                  │
    │  5a. Si partida activa:          │
    │  ◄── server:session:recovered    │
    │  ◄── server:game:private_hand    │
    │                                  │
    │  5b. Si solo en lobby:           │
    │  ◄── server:lobby:recovered      │
    │  ◄── server:lobby:state_updated  │
    │                                  │
    │  6. Flujo normal de la partida   │
```

---

## 2. Paso previo: Obtener el wsToken

Antes de abrir el socket, el frontend **necesita un `wsToken`** (JWT especial para WebSocket). Este token codifica el `userId`, `username` y el `lobbyCode` activo (si existe).

### Endpoint de Login

```
POST /auth/login
Content-Type: application/json

{
  "email": "jugador@example.com",
  "password": "mi_contraseña"
}
```

**Respuesta exitosa (200):**
```json
{
  "message": "Inicio de sesión exitoso.",
  "token": "<jwt_de_sesión_http>",
  "user": {
    "id": "u_abc123",
    "username": "jugador1"
  }
}
```

> ⚠️ Este `token` es el JWT de sesión HTTP, **no** el `wsToken`. Úsalo en el header `Authorization: Bearer <token>` para llamadas REST.

---

### Endpoint de Refresh de Sesión (obtiene el wsToken)

Llama a este endpoint **siempre antes de crear el socket**, incluso en el primer login.

```
POST /auth/refresh-session
Authorization: Bearer <jwt_de_sesión_http>
```

**Respuesta (200):**
```json
{
  "message": "Ticket de sesión WebSocket refrescado correctamente.",
  "wsToken": "<jwt_corto_para_socket>",
  "lobbyCode": "ABCD",
  "activeSession": true
}
```

| Campo           | Tipo              | Descripción                                                         |
|-----------------|-------------------|---------------------------------------------------------------------|
| `wsToken`       | `string`          | JWT firmado para el handshake WebSocket. **Usar este, no el token HTTP.** |
| `lobbyCode`     | `string \| null`  | Código de sala activa (4 chars). `null` si el usuario no está en ningún lobby. |
| `activeSession` | `boolean`         | `true` si hay una partida/lobby en curso al que reconectar.         |

> 💡 El `wsToken` expira en **2 minutos**. Llama a `refresh-session` justo antes de conectar, no lo almacenes en `localStorage` de forma indefinida.

---

### Payload decodificado del JWT (wsToken)

El middleware del servidor lee estos campos automáticamente del token:

```ts
{
  id: string;          // userId — identificador único en toda la aplicación
  username: string;    // Nombre visible del jugador
  lobbyCode: string;   // Código de sala. Cadena vacía ("") si no está en ninguna sala
}
```

> 🔒 **Seguridad**: El `lobbyCode` que el backend utiliza **siempre** viene del token, nunca del payload del cliente. Esto impide que un jugador se auto-asigne a salas ajenas.

---

## 3. Conexión

Una vez obtenido el `wsToken`, crea la conexión:

```ts
import { io, Socket } from 'socket.io-client';

const socket: Socket = io('http://localhost:3000', {
  auth: {
    token: wsToken   // ← JWT obtenido de /auth/refresh-session
  },
  transports: ['websocket'],   // Evita el polling HTTP innecesario
  reconnection: true,          // Socket.IO gestiona la reconexión automáticamente
  reconnectionAttempts: 5,
  reconnectionDelay: 1000,
});
```

### Opción alternativa (Postman / entornos de testing)

Si el cliente no puede usar `auth`, el servidor también acepta el token como header HTTP:

```
Authorization: Bearer <wsToken>
```

### Eventos nativos del socket a escuchar

```ts
socket.on('connect', () => {
  console.log('✅ Conectado. socket.id:', socket.id);
  // Aquí puedes emitir client:lobby:join si no hay reconexión automática
});

socket.on('connect_error', (err: Error) => {
  console.error('❌ Error de conexión:', err.message);
  // err.message posibles:
  //   - 'Autenticación denegada: wsToken ausente'
  //   - 'Autenticación denegada: Ticket inválido o expirado'
});

socket.on('disconnect', (reason: string) => {
  console.warn('🔌 Desconectado:', reason);
  // Posibles valores: 'io server disconnect', 'transport close', 'ping timeout', ...
});
```

> ⚠️ **IMPORTANTE:** Si el `wsToken` está ausente, ha expirado o tiene firma inválida, el servidor rechaza la conexión en el handshake y el evento `connect` **nunca se dispara**. Aparece `connect_error` en su lugar.

---

## 4. Autenticación

El middleware `authenticateSocket` se ejecuta **automáticamente** en cada intento de conexión. El frontend no necesita hacer nada especial más allá de pasar el `wsToken` en el handshake.

### Flujo interno del middleware (para referencia)

```
Cliente envía wsToken
         │
         ▼
  ¿Está en auth.token?
  ├─ Sí → lo usa
  └─ No → busca en headers Authorization

         │
         ▼
  jwt.verify(token, JWT_SECRET)
  ├─ OK → socket.user = { id, username }
  │        socket.data.lobbyCode = lobbyCode del token
  │        → next() [conexión aceptada]
  └─ Error → next(Error) [conexión rechazada → connect_error en cliente]
```

### Lo que el servidor inyecta en el socket tras autenticación

| Propiedad              | Tipo              | Valor                                      |
|------------------------|-------------------|--------------------------------------------|
| `socket.user.id`       | `string`          | ID del usuario                             |
| `socket.user.username` | `string`          | Nombre del jugador                         |
| `socket.data.lobbyCode`| `string \| undefined` | Código de sala (si estaba en una)      |

> 💡 Desde el frontend, **siempre usa el `userId` del JWT** como identificador del jugador, nunca uses `socket.id` — este cambia en cada reconexión.

---

## 5. Qué ocurre en el servidor al conectarse

Cuando el handshake es exitoso, el servidor ejecuta la siguiente secuencia **automáticamente** (sin que el frontend deba emitir nada):

```
1. Registra actividad AFK inicial (timestamp en Redis)
2. Encola un job de check-AFK para 30 minutos
3. Detecta conexión duplicada del mismo userId (multipestaña)
   └─ Si hay socket previo → emite server:force_disconnect al antiguo y lo desconecta
4. Guarda el nuevo socket en el mapa en memoria (userId → socket)
5. Une el socket a la sala personal: socket.join(userId)
6. Auto-reconexión (si lobbyCode está en el token):
   ├─ Busca partida activa en Redis
   │  └─ Si existe → emite server:session:recovered + server:game:private_hand
   └─ Si no existe (estaba en lobby) → re-une al lobby, emite server:lobby:recovered
                                        + server:lobby:player_reconnected al resto
                                        + server:lobby:state_updated a toda la sala
```

---

## 6. Sesión: Sala personal y lobbies

### Sala personal (Room del userId)

Al conectarse, el servidor une automáticamente al socket a una sala privada con su propio `userId`:

```
socket.join(userId)   // Hecho automáticamente por el servidor
```

Esta sala se usa para **eventos privados**:
- `server:game:private_hand` — La mano de cartas del jugador
- `server:game:duel_available` — Notificación de duelo disponible
- `server:session:recovered` — Estado de la partida al reconectarse
- `server:lobby:recovered` — Estado del lobby al reconectarse
- `server:force_disconnect` — Desconexión forzada por multipestaña

### Sala del lobby (Room del lobbyCode)

Cuando el jugador se une al lobby, el servidor también lo une a la room del código de sala. Esta room recibe **todos los eventos públicos**:
- `server:lobby:state_updated`
- `server:game:started`
- `server:game:state_updated`
- `server:game:special_event`
- `server:chat:message_received`
- etc.

```ts
// El cliente emite esto para unirse al lobby (si no hay reconexión automática)
socket.emit('client:lobby:join');
// El servidor hace internamente: socket.join(lobbyCode)
```

| Room        | Miembros                          | Eventos que recibe                        |
|-------------|-----------------------------------|-------------------------------------------|
| `userId`    | Solo ese socket                   | Eventos privados: mano, duelo, reconexión |
| `lobbyCode` | Todos los jugadores de esa sala   | Estado del lobby, estado del juego, chat  |

---

## 7. Desconexión

### Desconexión accidental (F5, pérdida de red, cierre de pestaña)

```
Evento: 'disconnect'  (nativo de Socket.IO)
```

Cuando ocurre una desconexión accidental:
- El servidor **elimina el socket del mapa en memoria**
- **Redis NO se modifica** — el jugador sigue existiendo en el lobby/partida
- Una reconexión posterior con el mismo `wsToken` restaura el estado completo

> ✅ **No hagas nada especial** en el evento `disconnect` para desconexiones accidentales. El sistema de reconexión lo maneja automáticamente.

### Desconexión voluntaria (el jugador abandona el lobby)

```ts
// El jugador pulsa "Salir del lobby"
socket.emit('client:lobby:leave');
```

Esta acción:
1. Elimina al jugador de Redis (leaveLobby)
2. Lo saca de la room del lobby en Socket.IO
3. Limpia `socket.data.lobbyCode`
4. Notifica al resto con `lobby:player_left` y `server:lobby:state_updated`

> ⚠️ `client:lobby:leave` es intencional y **sí modifica Redis**. No confundir con un `disconnect` accidental.

### Evento `disconnect` en el handler de lobby

Cuando el socket se desconecta mientras está en un lobby, el servidor también ejecuta `leaveLobby` en Redis. Esto significa que al reconectarse, el servidor volverá a añadir al jugador al lobby (`joinLobby`) y emitirá el estado actualizado.

---

## 8. Reconexión

### Reconexión automática de Socket.IO

Socket.IO intenta reconectarse automáticamente si se configura así. Cuando logra restablecer la conexión TCP, el servidor ejecuta toda la secuencia del paso 5 de nuevo (incluyendo la auto-recuperación de sesión).

```ts
// Configuración recomendada al crear el socket
const socket = io('http://localhost:3000', {
  auth: { token: wsToken },
  reconnection: true,
  reconnectionAttempts: 5,      // Número de intentos antes de rendirse
  reconnectionDelay: 1000,      // ms entre intentos
  reconnectionDelayMax: 5000,   // Máximo entre intentos
});
```

### ⚠️ El wsToken caduca en 2 minutos

Si la desconexión dura más de 2 minutos, el `wsToken` habrá expirado y Socket.IO fallará al reconectar (el handshake será rechazado).

**Solución:** Actualiza el token dinámicamente antes de cada intento de reconexión:

```ts
socket.on('reconnect_attempt', async () => {
  // Pide un nuevo wsToken al backend con el token HTTP (que dura más)
  const { wsToken: newToken } = await fetch('/auth/refresh-session', {
    method: 'POST',
    headers: { Authorization: `Bearer ${httpToken}` }
  }).then(r => r.json());

  // Actualiza el token que Socket.IO usará en el handshake
  socket.auth = { token: newToken };
});

socket.on('reconnect', (attemptNumber: number) => {
  console.log(`✅ Reconectado tras ${attemptNumber} intento(s)`);
  // La recuperación de sesión llega automáticamente por server:session:recovered
  // o server:lobby:recovered. NO hace falta emitir nada.
});

socket.on('reconnect_failed', () => {
  console.error('❌ No se pudo reconectar. Redirigir al usuario al login.');
  redirectToLogin();
});
```

### Flujo completo de reconexión a partida

```
[Usuario pierde conexión]
         │
         ▼
Socket.IO intenta reconectar
         │
         ├─ wsToken aún válido? ──No──► refresh-session → nuevo wsToken → reintento
         │
         ▼
Handshake aceptado → servidor ejecuta auto-reconexión
         │
         ▼
¿Hay gameState en Redis?
├─ SÍ (partida en curso)
│    │
│    ├──► server:session:recovered   (a la room userId)
│    │    Payload: { lobbyCode, state: PublicGameState }
│    │
│    └──► server:game:private_hand   (a la room userId)
│         Payload: { hand: number[] }   ← la mano actual del jugador
│
└─ NO (solo hay lobby)
     │
     ├──► server:lobby:recovered          (a la room userId)
     │    Payload: { lobbyCode, lobby: LobbyState }
     │
     ├──► server:lobby:player_reconnected (al resto de la sala)
     │    Payload: { user: username, message: string }
     │
     └──► server:lobby:state_updated      (a toda la sala, incluido el reconectado)
          Payload: LobbyState completo
```

---

## 9. Control multipestaña

El servidor detecta si el mismo `userId` ya tiene una sesión activa y **desconecta la pestaña más antigua**.

### Evento que recibe la pestaña antigua

```
Evento: server:force_disconnect
Destino: Room userId (la sesión antigua)
```

```ts
{
  message: "Has abierto el juego en otra pestaña. Desconectando sesión anterior."
}
```

### Cómo manejarlo en el frontend

```ts
// ⚠️ Registra este listener ANTES de cualquier otra lógica de socket
socket.on('server:force_disconnect', ({ message }: { message: string }) => {
  alert(message);        // O un modal más elegante
  socket.disconnect();   // Desconectamos nosotros mismos para limpieza
  redirectToHome();      // Redirigimos al menú principal
});
```

> 🔴 **CRÍTICO:** Si no manejas este evento, el socket antiguo quedará en un estado inconsistente (desconectado por el servidor pero el frontend no lo sabrá).

---

## 10. Referencia de eventos — Conexión y Sesión

### Eventos de subida (Cliente → Servidor)

Estos son los únicos eventos relacionados con la conexión/sesión que el cliente emite durante el ciclo de vida descrito en este documento:

| Evento                | Cuándo emitirlo                             | Payload            |
|-----------------------|---------------------------------------------|--------------------|
| `client:lobby:join`   | Al entrar en la pantalla del lobby (si no hay reconexión automática) | _(ninguno)_ |
| `client:lobby:leave`  | Cuando el usuario pulsa "Salir del lobby"   | _(ninguno)_        |

> 💡 Los eventos `client:game:action`, `client:game:trigger_star`, `client:game:claim_star` y `client:chat:send` son para la lógica de juego y no afectan a conexión/sesión. Están documentados en `SOCKET_API.md`.

---

### Eventos de bajada (Servidor → Cliente) — Conexión y Sesión

#### `server:session:recovered`
**Cuándo llega:** Al reconectarse cuando hay una **partida en curso**.  
**Destino:** Room `userId` (solo el jugador que se reconecta)

```ts
{
  lobbyCode: string;
  state: PublicGameState;  // Estado público de la partida (sin manos ni mazo central)
}
```

```ts
socket.on('server:session:recovered', ({ lobbyCode, state }) => {
  // Restaurar la UI de la partida con el estado recibido
  setCurrentLobby(lobbyCode);
  renderGameBoard(state);
  // ⚠️ La mano del jugador llegará inmediatamente después en server:game:private_hand
});
```

> 💡 Tras `server:session:recovered`, el servidor emite automáticamente `server:game:private_hand` con la mano actual del jugador.

---

#### `server:lobby:recovered`
**Cuándo llega:** Al reconectarse cuando el usuario estaba en un **lobby de espera** (sin partida iniciada).  
**Destino:** Room `userId` (solo el jugador que se reconecta)

```ts
{
  lobbyCode: string;
  lobby: {
    lobbyCode: string;
    hostId: string;
    name: string;
    maxPlayers: number;
    engine: 'STANDARD' | 'STELLA';
    isPrivate: boolean;
    status: 'waiting' | 'playing';
    players: string[];   // Array de userIds
  }
}
```

```ts
socket.on('server:lobby:recovered', ({ lobbyCode, lobby }) => {
  setCurrentLobby(lobbyCode);
  renderLobbyScreen(lobby);
});
```

---

#### `server:lobby:player_reconnected`
**Cuándo llega:** Cuando un jugador se reconecta al lobby. Lo reciben **los demás jugadores** de la sala.  
**Destino:** Room `lobbyCode` (excluyendo al reconectado)

```ts
{
  user: string;     // username del jugador que se reconectó
  message: string;  // "jugador1 se ha reconectado a la sala."
}
```

```ts
socket.on('server:lobby:player_reconnected', ({ user, message }) => {
  showNotification(message);
  // El estado actualizado llegará en server:lobby:state_updated
});
```

---

#### `server:lobby:state_updated`
**Cuándo llega:** Siempre que el estado del lobby cambia (alguien entra, sale o se reconecta).  
**Destino:** Room `lobbyCode` (todos, incluido el reconectado)

```ts
{
  lobbyCode: string;
  hostId: string;
  name: string;
  maxPlayers: number;
  engine: 'STANDARD' | 'STELLA';
  isPrivate: boolean;
  status: 'waiting' | 'playing';
  players: string[];
}
```

```ts
socket.on('server:lobby:state_updated', (lobby) => {
  updatePlayerList(lobby.players);
  setCanStart(
    lobby.players.length >= 4 && lobby.hostId === myUserId
  );
});
```

---

#### `server:force_disconnect`
**Cuándo llega:** El servidor detecta que el mismo usuario abrió otra pestaña.  
**Destino:** Room `userId` del socket **antiguo**.

```ts
{ message: string }
```

_(Ver sección 9 para el código de manejo completo)_

---

#### `server:error`
**Cuándo llega:** Cualquier error de validación o lógica de negocio.  
**Destino:** Solo el socket que causó el error.

```ts
{
  message: string;
  code?: string;
}
```

```ts
socket.on('server:error', ({ message, code }) => {
  showErrorToast(message);
});
```

---

#### `server:game:private_hand`
**Cuándo llega:** Al iniciar la partida, al reconectarse durante una partida, al comenzar un nuevo turno, o al caer en la casilla Shuffle.  
**Destino:** Room `userId` (solo ese jugador)

```ts
{ hand: number[] }   // Array de IDs de cartas
```

```ts
socket.on('server:game:private_hand', ({ hand }) => {
  // ⚠️ SIEMPRE actualizar, puede llegar en cualquier momento
  updateMyHand(hand);
});
```

---

## 11. Diagramas de flujo

### Flujo de conexión inicial (primera vez, sin sesión activa)

```
Frontend                                    Backend
   │                                           │
   │─── POST /auth/login ──────────────────►  │
   │◄── { token, user } ───────────────────── │
   │                                           │
   │─── POST /auth/refresh-session ────────►  │
   │◄── { wsToken, lobbyCode:null, ... } ────  │
   │                                           │
   │─── io.connect({ auth: wsToken }) ──────► │
   │                                           │  authenticateSocket OK
   │                                           │  socket.join(userId)
   │◄── 'connect' ─────────────────────────── │
   │                                           │
   │─── emit('client:lobby:join') ──────────► │
   │◄── server:lobby:state_updated ─────────  │  (a toda la sala)
```

### Flujo de reconexión a partida en curso

```
Frontend                                    Backend
   │                                           │
   │  [Socket caído por F5 o drop de red]     │
   │                                           │
   │─── reconnect_attempt ──────────────────► │
   │    (actualiza wsToken si necesario)       │
   │                                           │
   │─── io.connect({ auth: newWsToken }) ───► │
   │                                           │  authenticateSocket OK
   │                                           │  lobbyCode en token → auto-reconexión
   │                                           │  Busca gameState en Redis → ENCONTRADO
   │◄── server:session:recovered ────────────  │  (a room userId)
   │◄── server:game:private_hand ────────────  │  (a room userId)
   │                                           │
   │  [Renderizar tablero con state recibido] │
   │  [Actualizar mano con hand recibido]      │
```

---

## 12. Checklist de integración

```
☐ Siempre llamar a /auth/refresh-session ANTES de crear el socket
☐ Pasar wsToken en socket.auth.token, NO en query params
☐ Registrar 'server:force_disconnect' como PRIMER listener tras la conexión
☐ Registrar 'server:game:private_hand' en todo momento (llega sin aviso)
☐ Actualizar wsToken en el evento 'reconnect_attempt'
☐ NO usar socket.id como identificador de usuario (cambia en cada reconexión)
☐ Identificar siempre al jugador por el userId del JWT
☐ NO emitir nada en el evento 'reconnect' — la recuperación es automática
☐ Manejar 'connect_error' y mostrar mensaje al usuario si el token expiró
☐ Manejar 'reconnect_failed' y redirigir al login
```

---

## 13. Errores comunes y cómo manejarlos

| Situación                          | Evento / Síntoma                  | Solución                                          |
|------------------------------------|-----------------------------------|---------------------------------------------------|
| Token ausente en el handshake      | `connect_error: wsToken ausente`  | Llamar a `refresh-session` antes de conectar      |
| Token expirado (>2 min)            | `connect_error: Ticket inválido`  | `refresh-session` → nuevo `wsToken` → reconectar  |
| Mismo usuario en otra pestaña      | `server:force_disconnect`         | Desconectar y redirigir al menú                   |
| Desconexión accidental (F5/red)    | evento `disconnect`               | Socket.IO reconecta solo si está configurado      |
| El jugador no está en el lobby     | `server:error`                    | Mostrar mensaje. Re-emitir `client:lobby:join` si aplica |
| Partida terminada y se reconecta   | `server:lobby:recovered` con `status: 'waiting'` | Ir a la pantalla de lobby       |

---
