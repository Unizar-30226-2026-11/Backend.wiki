# 🔌 Guía de Integración WebSocket — Frontend

> Referencia técnica completa para el equipo de **Frontend**  
> Stack: **Socket.IO v4** · Servidor: `http://localhost:3000`

---

## Índice

1. [Flujo de Conexión: Paso a Paso](#1-flujo-de-conexión-paso-a-paso)
2. [Autenticación](#2-autenticación)
3. [Sala de Espera (Lobby)](#3-sala-de-espera-lobby)
4. [Partida (Game)](#4-partida-game)
5. [Chat](#5-chat)
6. [Reconexión y Sesión](#6-reconexión-y-sesión)
7. [Errores y Casos Límite](#7-errores-y-casos-límite)
8. [Referencia Rápida de Eventos](#8-referencia-rápida-de-eventos)
9. [Checklist de Integración](#9-checklist-de-integración)

---

## 1. Flujo de Conexión: Paso a Paso

Antes de conectar al WebSocket hay que pasar siempre por los endpoints HTTP de la API REST para obtener el `wsToken`. A continuación se muestra el flujo completo ordenado:

```
[Pantalla de Inicio]
        │
        ▼ (1) POST /api/auth/login  →  jwtToken del usuario
        │
[Pantalla de Lista de Salas]
        │
        ├─► (2a) Si CREA sala:  POST /api/lobby              →  lobbyCode + wsToken
        │
        └─► (2b) Si SE UNE:     POST /api/lobby/:code/join   →  wsToken
        │
[Pantalla de Lobby - Sala de Espera]
        │
        ▼ (3) io.connect con wsToken
        │
        ▼ (4) socket.emit('client:lobby:join')  ← ¡OBLIGATORIO!
        │
        │    El servidor emite ──► server:lobby:state_updated (a todos)
        │
[El host pulsa "Iniciar Partida"]
        │
        ▼ (5) socket.emit('client:lobby:start')
        │
        │    El servidor emite ──► server:game:started (a todos)
        │                   └──► server:game:private_hand (a cada jugador)
        │
[Pantalla de Juego]
```

---

## 2. Autenticación

### 2.1 Obtención del `wsToken`

Un `wsToken` es un JWT especial distinto al JWT de login. Se obtiene de:

| Acción | Endpoint | Respuesta |
|--------|----------|-----------|
| Crear sala | `POST /api/lobby` | `{ wsToken, lobbyCode }` |
| Unirse a sala | `POST /api/lobby/:lobbyCode/join` | `{ wsToken, lobbyCode }` |

El `wsToken` tiene una vigencia de **5 minutos**. Si expira antes de conectarse, el usuario deberá volver a hacer el request HTTP.

### 2.2 Conectar al WebSocket

```js
import { io } from 'socket.io-client';

const socket = io('http://localhost:3000', {
  auth: {
    token: wsToken  // ← JWT obtenido del endpoint REST
  },
  transports: ['websocket'] // Forzar WebSocket puro (sin polling)
});
```

> [!IMPORTANT]
> El `wsToken` debe ir en `auth.token` del handshake, **no en los headers**. Si el token está ausente, expirado o es inválido, la conexión es rechazada directamente antes de llegar a ningún handler.

### 2.3 Payload del JWT (para referencia)

El servidor extrae internamente del token:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | `string` | ID del usuario — formato `"u_123"` |
| `username` | `string` | Nombre de usuario visible |
| `lobbyCode` | `string` | Código de sala de 4 caracteres |

**No necesitas decodificar el token en el Frontend.** El servidor usa estos datos para identificar al usuario en cada evento.

---

## 3. Sala de Espera (Lobby)

### 3.1 Entrar al Lobby — `client:lobby:join`

> [!IMPORTANT]
> Este es el **paso más crítico** y la fuente del bug de "no aparecen los jugadores". Emitir este evento es **obligatorio** nada más conectarse. Sin él, el jugador **no queda registrado** en Redis y su nombre no aparece en la lista del resto de participantes.

```js
socket.on('connect', () => {
  // ✅ Emitir SIEMPRE al conectarse a la pantalla del lobby
  socket.emit('client:lobby:join');
});
```

**Respuesta del servidor**

 → 1.`server:lobby:player_joined` a toda la sala:
 
```ts
// server:lobby:player_joined
{
user: socket.user?.username,
message: `${socket.user?.username} se ha unido a la sala.`,
      
}
```

→ 2.`server:lobby:state_updated` a toda la sala:


```ts
// server:lobby:state_updated
{
  lobbyCode: string;    // "ABCD"
  hostId: string;       // "u_1"
  name: string;         // "Partida de prueba"
  maxPlayers: number;   // 6
  engine: 'STANDARD' | 'STELLA';
  isPrivate: boolean;
  status: 'waiting' | 'playing';
  players: string[];    // ["u_1", "u_2", ...] — IDs de los jugadores
}
```

```js
socket.on('server:lobby:state_updated', (lobby) => {
  renderPlayerList(lobby.players);
  // Mostrar botón "Iniciar" solo si eres el host y hay ≥ 4 jugadores
  if (lobby.hostId === myUserId && lobby.players.length >= 4) {
    showStartButton();
  }
});
```

---

### 3.2 Salir del Lobby — `client:lobby:leave`

Para abandonar voluntariamente la sala (el usuario pulsa "Salir"):

```js
socket.emit('client:lobby:leave');
```

No tiene payload. El servidor actualiza Redis y avisa al resto de la sala mediante: 


**Respuesta del servidor**

 → 1.`server:lobby:player_left` a toda la sala:
 
```ts
// server:lobby:player_left
{
user: socket.user?.username,
message: `${socket.user?.username} ha abandonado la sala.`,
      
}
```

→ 2.`server:lobby:state_updated` a toda la sala (estructura del mensaje explicada en 3.2)


---

### 3.3 Iniciar Partida — `client:lobby:start`

Solo lo puede emitir el **host**. Validaciones del servidor:
- El emisor debe ser el `hostId` del lobby.
- Mínimo **4 jugadores** conectados.

```js
socket.emit('client:lobby:start');
// Opcionalmente, permite usar un mazo predefinido en lugar del dinámico:
socket.emit('client:lobby:start', { useDynamicPool: false });
```

**Respuestas del servidor (éxito):**

```js
// 1. A toda la sala — navegar al tablero
socket.on('server:game:started', ({ state, message }) => {
  // state = PublicGameState (ver sección 4)
  navigateToGameBoard(state);
});

// 2. Solo a este jugador — su mano privada de cartas
socket.on('server:game:private_hand', ({ hand }) => {
  // hand = number[] — IDs de las cartas de este jugador
  renderMyHand(hand);
});
```

> [!WARNING]
> `server:game:started` y `server:game:private_hand` llegan **simultáneamente y en orden indeterminado**. El código debe manejar ambos de forma independiente y no asumir que uno llega antes que el otro.

---

## 4. Partida (Game)

### 4.1 Estado Público del Juego (`PublicGameState`)

El estado que llega en `server:game:started` y `server:game:state_updated` tiene este formato:

```ts
// Modo STANDARD (Dixit)
interface PublicGameState {
  lobbyCode: string;
  mode: 'STANDARD';
  phase: 'STORYTELLING' | 'SUBMISSION' | 'VOTING' | 'SCORING' | 'FINISHED';
  status: 'playing' | 'finished';
  players: string[];              // ["u_1", "u_2", ...]
  disconnectedPlayers: string[];
  winners?: string[];
  scores: Record<string, number>; // { "u_1": 12, "u_2": 7 }
  currentRound: {
    storytellerId: string;
    clue: string | null;
    storytellerCardId: number | null;
    playedCards: Record<string, number>; // { "u_1": 42 }  — visible solo en VOTING/SCORING
    boardCards: number[];                // Cartas mezcladas visibles en tablero
    votes: Array<{ voterId: string; targetCardId: number }>;
  };
  isStarActive: boolean;
  starExpiresAt: number;          // Unix timestamp en ms
  boardRegistry: Record<number, string[]>; // Historial de casillas activadas
  activeModifiers: Record<string, { type: 'HAND_LIMIT'; value: number; turnsLeft: number }>;
  // ⚠️ hands, centralDeck y discardPile NO están incluidos (son privados)
}

// Modo STELLA
interface PublicGameStateStella {
  lobbyCode: string;
  mode: 'STELLA';
  phase: 'STELLA_WORD_REVEAL' | 'STELLA_MARKING' | 'STELLA_REVEAL' | 'SCORING' | 'FINISHED';
  status: 'playing' | 'finished';
  players: string[];
  disconnectedPlayers: string[];
  scores: Record<string, number>;
  currentRound: {
    word: string | null;
    boardCards: number[];              // Siempre 15 cartas
    playerMarks: Record<string, number[]>;
    revealedCards: number[];
    currentScoutId: string | null;
    fallenPlayers: string[];
    inTheDarkPlayerId: string | null;
    roundScores: Record<string, number>;
    successfulMarks: Record<string, number>;
  };
}
```

> [!NOTE]
> `hands`, `centralDeck` y `discardPile` **nunca están en el estado público**. La mano propia solo llega por `server:game:private_hand` en el canal privado del jugador.

---

### 4.2 Canal Principal de Acciones — `client:game:action`

Todas las acciones del juego se envían por un único evento. El campo `actionType` actúa como discriminador:

```ts
socket.emit('client:game:action', {
  lobbyCode: string;      // "ABCD"
  actionType: string;     // Ver tabla abajo
  payload?: object;       // Datos específicos según actionType
});
```

**Tabla de acciones:**

| `actionType` | Fase requerida | `payload` | Quién puede emitir |
|---|---|---|---|
| `SEND_STORY` | `STORYTELLING` | `{ cardId: number, clue: string }` | Solo el Storyteller |
| `SUBMIT_CARD` | `SUBMISSION` | `{ cardId: number }` | Cualquier no-Storyteller |
| `CAST_VOTE` | `VOTING` | `{ cardId: number }` | Cualquier no-Storyteller |
| `NEXT_ROUND` | `SCORING` | _(ninguno)_ | Cualquier jugador |
| `RESOLVE_DUEL` | Casilla de Duelo | `{ targetId: string }` | El jugador que cayó en casilla |
| `CHANGE_MODE` | Pre-partida | `{ mode: 'STANDARD' \| 'STELLA' }` | Solo el host |
| `STELLA_SUBMIT_MARKS` | `STELLA_MARKING` | `{ cardIds: number[] }` | Cada jugador |
| `STELLA_REVEAL_MARK` | `STELLA_REVEAL` | `{ cardId: number }` | El Scout actual (`currentScoutId`) |

**Ejemplos:**

```js
// Storyteller envía su historia
socket.emit('client:game:action', {
  lobbyCode: 'ABCD',
  actionType: 'SEND_STORY',
  payload: { cardId: 42, clue: 'El mar infinito' }
});

// No-Storyteller envía su carta
socket.emit('client:game:action', {
  lobbyCode: 'ABCD',
  actionType: 'SUBMIT_CARD',
  payload: { cardId: 17 }
});

// No-Storyteller vota
socket.emit('client:game:action', {
  lobbyCode: 'ABCD',
  actionType: 'CAST_VOTE',
  payload: { cardId: 17 }  // ← ID de la carta por la que vota, no del jugador
});
```

**Respuesta** tras cualquier acción → `server:game:state_updated` a toda la sala + `server:game:private_hand` a cada jugador:

```js
socket.on('server:game:state_updated', ({ state, lastAction }) => {
  // state = PublicGameState
  // lastAction = string — qué acción causó el cambio (ej: 'SEND_STORY')
  updateGameUI(state);
});
```

---

### 4.3 Máquina de Estados

**Modo STANDARD:**
```
STORYTELLING ──(SEND_STORY)──► SUBMISSION ──(SUBMIT_CARD ×todos)──► VOTING
                                                                          │
                     STORYTELLING ◄──(NEXT_ROUND)──── SCORING ◄──(CAST_VOTE ×todos)
                     (nueva ronda)                       │
                                                      FINISHED (si alguien ≥ 42 pts)
```

**Modo STELLA:**
```
STELLA_WORD_REVEAL ──► STELLA_MARKING ──(SUBMIT_MARKS ×todos)──► STELLA_REVEAL
                                                                        │
STELLA_WORD_REVEAL ◄──(NEXT_ROUND)──────── SCORING ◄──(REVEAL_MARK ×todos los scouts)
   (nueva ronda)                               │
                                            FINISHED (si alguien ≥ 30 pts)
```

**Timeouts automáticos (BullMQ):**

| Fase | Timeout | Acción automática del servidor |
|---|---|---|
| `STORYTELLING` | 60 s | Juega carta aleatoria por el Storyteller AFK |
| `SUBMISSION` | 45 s | Juega carta aleatoria por cada no-Storyteller AFK |
| `VOTING` | 45 s | Vota aleatoriamente por cada jugador AFK |
| `SCORING` | 10 s | Llama `NEXT_ROUND` automáticamente |

> [!TIP]
> No implementes reintentos ni timers en el frontend. El servidor los gestiona por su cuenta con BullMQ. Solo escucha `server:game:state_updated` y renderiza.

---

### 4.4 Mano Privada — `server:game:private_hand`

Este evento llega **en múltiples momentos**, no solo al inicio:

- Al iniciar la partida
- Al comenzar cada nueva ronda (`NEXT_ROUND`)
- Si el jugador cae en casilla **Shuffle**
- Al reconectarse a una partida en curso

```js
// ✅ Actualizar siempre que llegue, sin condicionarlo a ninguna fase
socket.on('server:game:private_hand', ({ hand }) => {
  // hand = number[] — IDs de cartas de este jugador
  myHand = hand;
  renderMyHand(hand);
});
```

---

### 4.5 Tablero — Casillas Especiales

Cuando un jugador pisa una casilla especial, llegará `server:game:special_event` a toda la sala:

```ts
// server:game:special_event
{
  effect: 'ODD' | 'EVEN' | 'EQUILIBRIUM' | 'SHUFFLE' | 'CARD_BONUS' | 'STELLA_BONUS_PLACEHOLDER';
  pId?: string;      // userId del jugador afectado
  points?: number;   // Puntos ganados/perdidos (ODD, EVEN)
  squareId?: number; // Nº de casilla (ODD, EVEN)
  amount?: number;   // Modificador de cartas (CARD_BONUS)
  message?: string;  // Texto descriptivo (STELLA_BONUS_PLACEHOLDER)
}
```

```js
socket.on('server:game:special_event', (ev) => {
  switch (ev.effect) {
    case 'ODD':
    case 'EVEN':
      showToast(`${ev.pId}: ${ev.points > 0 ? '+' : ''}${ev.points} pts (casilla ${ev.squareId})`);
      break;
    case 'EQUILIBRIUM':
      showToast('¡Equilibrio! Todos avanzan según su ranking');
      break;
    case 'SHUFFLE':
      showToast(`${ev.pId} recibió una nueva mano de cartas`);
      break;
    case 'CARD_BONUS':
      showToast(`${ev.pId}: ${ev.amount > 0 ? '+' : ''}${ev.amount} cartas durante 2 rondas`);
      break;
  }
});
```

**Mapa de casillas especiales:**

| Posición | Tipo | Efecto |
|---|---|---|
| 5, 9 | IMPAR | 1º llegado: +1, 2º: -1, 3º: +2, 4º: -2, ... |
| 7, 11 | PAR | 1º: -1, 2º: +1, 3º: -2, 4º: +2, ... |
| 15, 21, 31, 37 | Bonus Aleatorio | ±1-3 cartas extra durante 2 rondas |
| 18, 34 | Shuffle | Toda la mano descartada y nuevas cartas robadas |
| 25, 40 | Duelo | Ver 4.6 |
| 27 | Equilibrio ★ | Cada jugador +N pts según su posición ranking |
| 42 | META 🏁 | `phase → FINISHED` |

> [!NOTE]
> Las casillas IMPAR/PAR solo tienen efecto la **primera vez** que cada jugador las pisa. Las siguientes veces se ignoran.

---

### 4.6 Duelo — `server:game:duel_available`

Este evento llega **solo** al jugador que pisó la casilla de duelo (canal privado `userId`):

```ts
// server:game:duel_available
{ challengerId: string }  // El propio userId del jugador
```

```js
socket.on('server:game:duel_available', ({ challengerId }) => {
  // Mostrar modal para elegir rival
  showDuelModal(availablePlayers, (selectedTargetId) => {
    socket.emit('client:game:action', {
      lobbyCode: currentLobbyCode,
      actionType: 'RESOLVE_DUEL',
      payload: { targetId: selectedTargetId }
    });
  });
});
```

---

### 4.7 Estrella Fugaz (Mini-juego)

#### Activar estrella (solo el servidor la lanza, pero puede dispararse desde el cliente)

```js
// Cualquier jugador puede lanzar la estrella
socket.emit('client:game:trigger_star', { lobbyCode: 'ABCD' });
```

#### Aparición de la estrella — `star_spawned` (a toda la sala)

```ts
{
  starId: string;   // "star_1712580000000"
  path: {
    start: { x: number; y: number };  // Coordenadas % de pantalla (0–100)
    end:   { x: number; y: number };
  };
  duration: number; // ms que dura la estrella (2000–4000 ms)
}
```

```js
socket.on('star_spawned', ({ path, duration, starId }) => {
  animateStar(path, duration);
  // Mostrar botón clickeable durante `duration` ms
  showClaimButton(starId, duration, () => {
    socket.emit('client:game:claim_star', { lobbyCode: currentLobbyCode });
  });
});
```

#### Estrella reclamada — `star_claimed` (a toda la sala)

```ts
{
  winnerId: string;
  newScores: Record<string, number>;  // Puntuaciones con el +3 ya aplicado
}
```

```js
socket.on('star_claimed', ({ winnerId, newScores }) => {
  hideStar();
  showToast(`${winnerId} ganó la estrella (+3 pts)!`);
  updateScoreboard(newScores);
});
```

> [!NOTE]
> Si nadie reclama la estrella antes de que expire `duration`, desaparece automáticamente (el servidor la desactiva). No hace falta manejar un timer en el frontend; simplemente esconder el elemento al expirar el tiempo de la animación.

---

### 4.8 Mazo Rebarajado — `server:game:deck_reshuffled`

El mazo central se agotó y los descartes se reciclaron:

```js
socket.on('server:game:deck_reshuffled', () => {
  // Mostrar animación visual: el descarte vuelve al mazo central
  animateDeckReshuffle();
});
```

---

## 5. Chat

### Enviar mensaje — `client:chat:send`

```ts
socket.emit('client:chat:send', {
  lobbyCode: string;  // 4 caracteres exactos
  text: string;       // Min 1, Max 255 caracteres
});
```

### Recibir mensaje — `server:chat:message_received` (a toda la sala)

```ts
{
  username: string;
  text: string;
  timestamp: string;  // ISO 8601 — ej: "2025-04-09T16:00:00.000Z"
}
```

```js
socket.on('server:chat:message_received', ({ username, text, timestamp }) => {
  appendChatMessage({ username, text, timestamp });
});
```

---

## 6. Reconexión y Sesión

El backend saca al usuario del lobby al desconectarse y comunica la desconezión mediante `server:lobby:player_left´. Acto seguido, emite el nuevo estado sin el jugador en la partida (`server:lobby:state_updated`).

### Desconexión a lobby — `server:lobby:player_left`

```ts
{ //server:lobby:player_left
  user: socket.user?.username,
  "message": `${socket.user?.username} se ha desconectado de la sala.`
}
```

Tras la reconexión, con el mismo `wsToken` (mientras no haya expirado), el servidor informa de la reconexión del jugador mediante `server:lobby:player_reconnected`al resto de jugadores, informa al jugador reconectado del estado restaurado (`server:session:recovered`) e informa al resto de jugadores del nuevo estado tras la reconexión mediante `server:lobby:state_updated`.

### Reconexión a lobby — `server:lobby:player_reconnected`

```ts
{ //server:lobby:player_reconnected
  user: socket.user?.username,
  "message": `${socket.user?.username} se ha reconectado a la sala.`
}
```



### Reconexión a partida en curso — `server:session:recovered`

```ts
{
  lobbyCode: string;
  state: PublicGameState;  // Estado actual de la partida
}
```

```js
socket.on('server:session:recovered', ({ lobbyCode, state }) => {
  // Navegar directamente al tablero
  navigateToGameBoard(lobbyCode, state);
  // Nota: inmediatamente después llegará server:game:private_hand con tu mano actual
});
```

### Reconexión a lobby en espera — `server:lobby:recovered`

```ts
{
  lobbyCode: string;
  lobby: LobbyState;  // Estado actual del lobby
}
```

```js
socket.on('server:lobby:recovered', ({ lobbyCode, lobby }) => {
  // Mostrar directamente la sala de espera con el estado actual
  navigateToLobby(lobbyCode, lobby);
});
```

---

## 7. Errores y Casos Límite

### Errores del servidor — `server:error`

```ts
{
  message: string;
  code?: string;
}
```

```js
// ✅ Registrar SIEMPRE este listener
socket.on('server:error', ({ message }) => {
  showErrorToast(message);
});
```

Errores comunes que puede devolver el servidor:

| Mensaje | Causa |
|---|---|
| `"Autenticación denegada: wsToken ausente"` | No se pasó token en el handshake |
| `"Autenticación denegada: Ticket inválido o expirado"` | Token caducado (5 min) o firmado incorrectamente |
| `"Solo el líder puede empezar la partida."` | `client:lobby:start` enviado por un no-host |
| `"Se requieren al menos 4 jugadores para iniciar."` | Menos de 4 jugadores en el lobby |
| `"La sala no existe o ha expirado."` | El lobby no está en Redis |
| `"Partida no encontrada o expirada."` | El estado de la partida no está en Redis |
| `"Formato de acción inválido"` | El payload de `client:game:action` no es válido |
| `"Formato de mensaje inválido"` | El texto del chat no cumple validación Zod |

### Conexión forzada por multipestaña — `server:force_disconnect`

Si el mismo usuario abre el juego en otra pestaña, el servidor desconecta la sesión antigua:

```ts
{ message: string }
```

```js
// ✅ Registrar ANTES de cualquier otra lógica
socket.on('server:force_disconnect', ({ message }) => {
  alert(message); // "Has abierto el juego en otra pestaña..."
  socket.disconnect();
  redirectToHome();
});
```

### Errores de conexión

```js
socket.on('connect_error', (error) => {
  // error.message = "Autenticación denegada: ..."
  console.error('Error de conexión:', error.message);
  // Redirigir al login si el token expiró
});
```

---

## 8. Referencia Rápida de Eventos

### Cliente → Servidor (Eventos que emite el Frontend)

| Evento | Cuándo | Payload |
|---|---|---|
| `client:lobby:join` | Al entrar a la pantalla del lobby | _(ninguno)_ |
| `client:lobby:leave` | Al pulsar "Salir" del lobby | _(ninguno)_ |
| `client:lobby:start` | Host pulsa "Iniciar Partida" | `{ useDynamicPool?: boolean }` |
| `client:game:action` | Cualquier acción de juego | `{ lobbyCode, actionType, payload? }` |
| `client:game:trigger_star` | Lanzar estrella fugaz | `{ lobbyCode }` |
| `client:game:claim_star` | Pulsar la estrella | `{ lobbyCode }` |
| `client:chat:send` | Enviar mensaje al chat | `{ lobbyCode, text }` |

### Servidor → Cliente (Eventos que escucha el Frontend)

| Evento | Destino | Cuándo llega |
|---|---|---|
| `server:lobby:state_updated` | Toda la sala | Alguien entra o sale del lobby |
| `server:game:started` | Toda la sala | La partida arranca |
| `server:game:state_updated` | Toda la sala | Cualquier acción de juego cambia el estado |
| `server:game:private_hand` | Solo ese jugador | Inicio, nueva ronda, shuffle o reconexión |
| `server:game:special_event` | Toda la sala | Alguien pisa una casilla especial |
| `server:game:duel_available` | Solo el retador | El jugador pisa casilla de duelo |
| `server:game:deck_reshuffled` | Toda la sala | El mazo central se rebarajó |
| `star_spawned` | Toda la sala | Aparece una estrella fugaz |
| `star_claimed` | Toda la sala | Alguien reclamó la estrella |
| `server:chat:message_received` | Toda la sala | Nuevo mensaje de chat |
| `server:session:recovered` | Solo ese jugador | Reconexión a partida en curso |
| `server:lobby:recovered` | Solo ese jugador | Reconexión a lobby en espera |
| `server:force_disconnect` | Solo ese jugador | Multipestaña detectada |
| `server:error` | Solo ese jugador | Error de validación o negocio |

---

## 9. Checklist de Integración

```
✅ Obtener wsToken del endpoint HTTP antes de conectar
✅ Pasar el token en auth.token (NO en headers)
✅ Registrar server:force_disconnect ANTES de cualquier otra lógica
✅ Emitir client:lobby:join nada más conectarse a la pantalla del lobby
✅ Escuchar server:game:private_hand en CUALQUIER fase (se actualiza sin aviso previo)
✅ Usar server:game:state_updated para detectar la fase y renderizar la UI
✅ Mostrar botón "Iniciar" solo si lobby.players.length >= 4 Y userId === hostId
✅ Escuchar server:session:recovered y server:lobby:recovered para reconexiones
✅ Manejar star_spawned / star_claimed para el mini-juego Estrella Fugaz
✅ No usar socket.id como identificador — usar siempre el userId del JWT (u_123)
✅ No implementar timers de timeout de fase — el servidor los gestiona automáticamente
✅ Siempre escuchar server:error para mostrar mensajes de error al usuario
```

---

## Notas Adicionales

- **Un único namespace**: Solo se usa el namespace por defecto (`/`). No hay namespaces separados para lobby, juego o chat.
- **IDs de usuario**: Siempre en formato `"u_123"` (prefijo `u_` + id numérico). Nunca usar `socket.id` para identificar jugadores.  
- **Orden de eventos**: `server:game:started` y `server:game:private_hand` pueden llegar en cualquier orden al inicio de partida. Diseñar el código para manejar ambos de forma independiente.
- **Reconexión transparente**: Al perder conexión (F5, red caída), simplemente volver a conectar con el mismo `wsToken` válido. El servidor devuelve el estado automáticamente sin necesidad de volver a emitir nada.
