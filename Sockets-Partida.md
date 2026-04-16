# 🎮 Guía de la Partida — Sockets, Eventos, Tipos y Flujo de Datos

> **Audiencia:** Equipo de Frontend  
> **Servidor:** `http://localhost:3000`  
> **Requisito previo:** El jugador debe estar conectado con un `wsToken` que contenga el `lobbyCode`. Ver `sockets_conexion_auth_reconexion_sesion.md` y `sockets_lobby.md`.

---

## Índice

1. [Arranque de la partida](#1-arranque-de-la-partida)
2. [Tipos — PublicGameState](#2-tipos--publicgamestate)
3. [Tipos — Carta hidratada](#3-tipos--carta-hidratada)
4. [Canal único de acciones: `client:game:action`](#4-canal-único-de-acciones-clientgameaction)
5. [Eventos cliente → servidor (todos)](#5-eventos-cliente--servidor-todos)
6. [Eventos servidor → cliente (todos)](#6-eventos-servidor--cliente-todos)
7. [Modo STANDARD — Máquina de estados](#7-modo-standard--máquina-de-estados)
8. [Modo STELLA — Máquina de estados](#8-modo-stella--máquina-de-estados)
9. [Tablero — Casillas especiales](#9-tablero--casillas-especiales)
10. [Minijuegos y duelos](#10-minijuegos-y-duelos)
11. [Estrella fugaz](#11-estrella-fugaz)
12. [Fin de partida y recompensas](#12-fin-de-partida-y-recompensas)
13. [Timeouts automáticos (BullMQ)](#13-timeouts-automáticos-bullmq)
14. [Diagramas de flujo](#14-diagramas-de-flujo)
15. [Referencia rápida de eventos](#15-referencia-rápida-de-eventos)
16. [Checklist de integración](#16-checklist-de-integración)

---

## 1. Arranque de la partida

La partida **no** se inicia mediante un evento de juego. La inicia el host desde el lobby con `client:lobby:start`. Cuando el backend procesa ese evento, emite dos tipos de mensajes que arrancan la UI del juego:

### `server:game:started` → a toda la sala (`lobbyCode`)

```ts
{
  message: string;       // "¡La partida ha comenzado!"
  state: PublicGameState;
  board: {
    id: string;          // "b_1"
    name: string;        // "CLASSIC"
    url_image: string;   // URL del tablero activo del host
  }
}
```

```ts
socket.on('server:game:started', ({ state, board }) => {
  loadBoardImage(board.url_image);
  renderGameBoard(state);
  // ⚠️ La mano privada llegará INMEDIATAMENTE después en server:game:private_hand
});
```

### `server:game:private_hand` → a cada jugador por su room personal (`userId`)

```ts
{
  hand: Array<{ id: string; url_image: string }>
  //    id        → "c_42"  (prefijo "c_" + id numérico)
  //    url_image → URL de la imagen de la carta
}
```

```ts
socket.on('server:game:private_hand', ({ hand }) => {
  // ⚠️ Actualizar SIEMPRE. Este evento llega en múltiples momentos:
  // - Inicio de partida
  // - Comienzo de cada nueva ronda (NEXT_ROUND)
  // - Tras caer en casilla Shuffle
  // - Al reconectarse durante una partida en curso
  renderMyHand(hand);
});
```

> ⚠️ **IMPORTANTE:** `server:game:private_hand` envía los objetos `{ id, url_image }` ya hidratados con información de la base de datos. No necesitas hacer peticiones adicionales para obtener las imágenes de las cartas.

---

## 2. Tipos — PublicGameState

El estado público de la partida no contiene información privada (`hands`, `centralDeck`, `discardPile` están excluidos). Llega en `server:game:started` y en cada `server:game:state_updated`.

### Modo STANDARD

```ts
interface PublicGameState {
  lobbyCode: string;
  mode: 'STANDARD';
  status: 'playing' | 'finished';
  phase: 'STORYTELLING' | 'SUBMISSION' | 'VOTING' | 'SCORING' | 'FINISHED';

  players: string[];               // Array de userIds
  disconnectedPlayers: string[];   // Jugadores que han perdido la conexión
  winners?: string[];              // Solo existe cuando phase === 'FINISHED'
  scores: Record<string, number>;  // { userId: puntuación }

  currentRound: {
    storytellerId: string;                   // userId del cuentacuentos actual
    clue: string | null;                     // Pista dada (null si aún no se ha dado)
    storytellerCardId: number | null;        // ID numérico de la carta del storyteller (null hasta que la juega)
    playedCards: Record<string, number>;     // { userId: cardId } — cartas enviadas a la mesa
    boardCards: number[];                    // IDs de cartas barajadas en la mesa (para votar)
    votes: Array<{ voterId: string; targetCardId: number }>; // Votos emitidos
  };

  isStarActive: boolean;
  starExpiresAt: number;           // Timestamp ms — cuándo expira la estrella

  isMinigameActive: boolean;       // Si true, la partida está BLOQUEADA esperando el minijuego
  activeConflict?: {
    player1: string;
    player2: string;
    isDuel: boolean;
  } | null;

  boardRegistry: Record<number, string[]>; // { squareId: [userId1, userId2, ...] } — quién pasó por cada casilla especial

  activeModifiers?: Record<string, {       // Modificadores temporales activos
    type: 'HAND_LIMIT';
    value: number;       // Cartas extra/menos (ej: +2 o -1)
    turnsLeft: number;   // Rondas restantes
  }>;
}
```

### Modo STELLA

```ts
interface PublicGameState {
  lobbyCode: string;
  mode: 'STELLA';
  status: 'playing' | 'finished';
  phase: 'STELLA_WORD_REVEAL' | 'STELLA_MARKING' | 'STELLA_REVEAL' | 'SCORING' | 'FINISHED';

  players: string[];
  disconnectedPlayers: string[];
  scores: Record<string, number>;

  currentRound: {
    word: string | null;                          // Palabra clave de la ronda
    boardCards: number[];                         // Siempre 15 cartas en mesa
    playerMarks: Record<string, number[]>;        // { userId: [cardIds marcadas] }
    revealedCards: number[];                      // Cartas ya reveladas públicamente
    currentScoutId: string | null;               // userId de quien tiene el turno de revelar
    fallenPlayers: string[];                      // Jugadores eliminados en esta ronda
    inTheDarkPlayerId: string | null;            // Jugador que marcó más cartas que los demás
    roundScores: Record<string, number>;          // Puntos temporales de esta ronda
    successfulMarks: Record<string, number>;      // Aciertos acumulados
  };

  isStarActive: boolean;
  starExpiresAt: number;
  isMinigameActive: boolean;
  activeConflict?: { player1: string; player2: string; isDuel: boolean } | null;
  boardRegistry: Record<number, string[]>;
}
```

---

## 3. Tipos — Carta hidratada

Las cartas llegan **siempre hidratadas** (con su URL de imagen) en los eventos de manos privadas.

```ts
interface HydratedCard {
  id: string;          // Formato: "c_<número>" (ej: "c_42")
  url_image: string;   // URL completa de la imagen de la carta
}

// En server:game:private_hand:
{ hand: HydratedCard[] }
```

> 💡 Los IDs de las cartas en `PublicGameState` (como `boardCards`, `playedCards`, `storytellerCardId`) son **números** sin hidrar. El frontend tiene que hacer la correspondencia con las cartas de la mano propia para renderizarlas. Las cartas en la mesa se conocen porque el estado las lista.

---

## 4. Canal único de acciones: `client:game:action`

Todas las acciones del juego van por un **único evento** con un campo `actionType` que discrimina qué hacer. El handler valida el payload con Zod antes de procesarlo.

### Estructura del evento

```ts
socket.emit('client:game:action', {
  lobbyCode: string;      // Código de 4 caracteres — exactamente el mismo del JWT
  actionType: string;     // Discriminador de la acción (ver tabla)
  payload?: object;       // Datos específicos de la acción
});
```

### Tabla completa de `actionType`

#### Acciones modo STANDARD

| `actionType`    | Fase requerida  | `payload`                              | Quién puede enviarlo            |
|-----------------|-----------------|----------------------------------------|---------------------------------|
| `SEND_STORY`    | `STORYTELLING`  | `{ cardId: number, clue: string }`     | Solo el `storytellerId`         |
| `SUBMIT_CARD`   | `SUBMISSION`    | `{ cardId: number }`                   | Cualquier no-storyteller        |
| `CAST_VOTE`     | `VOTING`        | `{ cardId: number }`                   | Cualquier no-storyteller        |
| `NEXT_ROUND`    | `SCORING`       | _(ninguno)_                            | Cualquier jugador (recomendado el host) |
| `RESOLVE_DUEL`  | Cualquiera      | `{ targetId: string }`                 | El jugador que cayó en casilla de duelo |
| `CHANGE_MODE`   | Pre-partida     | `{ mode: 'STANDARD' \| 'STELLA' }`    | Solo el host                    |

#### Acciones modo STELLA

| `actionType`          | Fase requerida      | `payload`                | Quién puede enviarlo             |
|-----------------------|---------------------|--------------------------|----------------------------------|
| `STELLA_SUBMIT_MARKS` | `STELLA_MARKING`    | `{ cardIds: number[] }`  | Cada jugador (una sola vez)      |
| `STELLA_REVEAL_MARK`  | `STELLA_REVEAL`     | `{ cardId: number }`     | Solo el `currentScoutId`         |
| `NEXT_ROUND`          | `SCORING`           | _(ninguno)_              | Cualquier jugador                |

### Ejemplos de código

```ts
// Storyteller manda su carta y pista
socket.emit('client:game:action', {
  lobbyCode: 'ABCD',
  actionType: 'SEND_STORY',
  payload: { cardId: 42, clue: 'El cielo infinito' }
});

// No-storyteller envía su carta
socket.emit('client:game:action', {
  lobbyCode: 'ABCD',
  actionType: 'SUBMIT_CARD',
  payload: { cardId: 17 }
});

// No-storyteller vota
socket.emit('client:game:action', {
  lobbyCode: 'ABCD',
  actionType: 'CAST_VOTE',
  payload: { cardId: 17 }
});

// Avanzar al siguiente turno
socket.emit('client:game:action', {
  lobbyCode: 'ABCD',
  actionType: 'NEXT_ROUND'
});

// Reto de duelo: elegir rival
socket.emit('client:game:action', {
  lobbyCode: 'ABCD',
  actionType: 'RESOLVE_DUEL',
  payload: { targetId: 'u_999' }
});

// STELLA: enviar marcas secretas
socket.emit('client:game:action', {
  lobbyCode: 'ABCD',
  actionType: 'STELLA_SUBMIT_MARKS',
  payload: { cardIds: [5, 12, 33] }
});

// STELLA: revelar una marca (solo cuando es tu turno como Scout)
socket.emit('client:game:action', {
  lobbyCode: 'ABCD',
  actionType: 'STELLA_REVEAL_MARK',
  payload: { cardId: 12 }
});
```

### Qué devuelve el servidor tras una acción

Tras procesar una acción, el servidor **siempre** emite:
1. `server:game:state_updated` → a toda la sala con el nuevo estado público
2. `server:game:private_hand` → a cada jugador individualmente con su mano actualizada
3. Emisiones adicionales si hay casillas especiales, minijuegos, etc.

---

## 5. Eventos cliente → servidor (todos)

| Evento                      | Cuándo emitirlo                                    | Payload                                                   |
|-----------------------------|----------------------------------------------------|-----------------------------------------------------------|
| `client:game:action`        | Para cualquier acción del juego                    | `{ lobbyCode, actionType, payload? }` (ver tabla §4)     |
| `client:game:trigger_star`  | El servidor no llama a esto automáticamente — es una funcionalidad para disparar una estrella manualmente | `{ lobbyCode: string }` |
| `client:game:claim_star`    | El usuario clica la estrella fugaz en pantalla     | `{ lobbyCode: string }`                                   |
| `client:game:end`           | Finalizar la partida manualmente (admin/debug)     | `{ lobbyCode: string }`                                   |

> ⚡ `client:game:trigger_star` activa manualmente la estrella fugaz. Si nadie la reclama, se desactiva sola al expirar.

---

## 6. Eventos servidor → cliente (todos)

### `server:game:started`
La partida ha comenzado. Se emite una sola vez.  
**Destino:** Room `lobbyCode`

```ts
{
  message: string;
  state: PublicGameState;
  board: { id: string; name: string; url_image: string; }
}
```

---

### `server:game:state_updated`
El estado público ha cambiado. Es el evento más frecuente durante la partida.  
**Destino:** Room `lobbyCode`

```ts
{
  state: PublicGameState;
  lastAction: string;  // ej: 'SEND_STORY', 'CAST_VOTE', 'NEXT_ROUND', 'KICK_PLAYER'...
}
```

```ts
socket.on('server:game:state_updated', ({ state, lastAction }) => {
  // Comprobar la fase para renderizar la UI correcta
  switch (state.phase) {
    case 'STORYTELLING': renderStorytellingUI(state); break;
    case 'SUBMISSION':   renderSubmissionUI(state);   break;
    case 'VOTING':       renderVotingUI(state);       break;
    case 'SCORING':      renderScoringUI(state);      break;
    case 'FINISHED':     renderEndScreen(state);      break;
  }
  updateScoreboard(state.scores);
});
```

---

### `server:game:private_hand`
La mano privada del jugador ha cambiado.  
**Destino:** Room `userId` (solo ese jugador)

```ts
{ hand: Array<{ id: string; url_image: string }> }
```

> ⚠️ Llega en: inicio de partida, cada `NEXT_ROUND`, tras `SHUFFLE`, y al reconectarse. **Siempre actualizar** al recibirlo.

---

### `server:game:special_event`
Un jugador ha aterrrizado en una casilla especial del tablero.  
**Destino:** Room `lobbyCode`

```ts
{
  effect: 'ODD' | 'EVEN' | 'EQUILIBRIUM' | 'SHUFFLE' | 'CARD_BONUS'
        | 'STELLA_SCORE_SWAP' | 'CONFLICT_RESOLVED' | 'CONFLICT_CANCELLED';
  pId?: string;       // userId afectado (no presente en EQUILIBRIUM)
  targetId?: string;  // En STELLA_SCORE_SWAP: el rival intercambiado
  points?: number;    // En ODD/EVEN: puntos ganados/perdidos (puede ser negativo)
  squareId?: number;  // En ODD/EVEN: posición en el tablero que activó el efecto
  amount?: number;    // En CARD_BONUS: modificador de cartas (+ = bonus, - = penalización)
  message?: string;   // Mensaje descriptivo (STELLA_SCORE_SWAP, CONFLICT_RESOLVED, etc.)
}
```

```ts
socket.on('server:game:special_event', (ev) => {
  switch (ev.effect) {
    case 'ODD':
    case 'EVEN':
      // Mostrar animación en la ficha del jugador + toast con puntos
      showToast(`${ev.pId}: ${ev.points > 0 ? '+' : ''}${ev.points} pts (casilla ${ev.squareId})`);
      break;
    case 'EQUILIBRIUM':
      showToast('¡Equilibrio! Cada jugador gana puntos según su posición en el ranking.');
      break;
    case 'SHUFFLE':
      showToast(`${ev.pId} ha cambiado toda su mano.`);
      break;
    case 'CARD_BONUS':
      showToast(`${ev.pId}: ${ev.amount > 0 ? '+' : ''}${ev.amount} cartas por 2 rondas.`);
      break;
    case 'STELLA_SCORE_SWAP':
      showToast(ev.message!); // "¡Caos de Stella! Has intercambiado tu puntuación con ..."
      break;
    case 'CONFLICT_RESOLVED':
      showToast(ev.message!); // "jugador1 ha ganado el Duelo/desempate"
      break;
    case 'CONFLICT_CANCELLED':
      showToast('El minijuego ha sido cancelado.'); // Timeout del fallback
      break;
  }
});
```

---

### `server:game:duel_available`
El jugador aterrizó en una casilla de duelo y debe elegir a su rival.  
**Destino:** Room `userId` — **solo** el jugador que cayó en la casilla

```ts
{ challengerId: string }   // userId del propio jugador (para que sepa que es su turno)
```

```ts
socket.on('server:game:duel_available', ({ challengerId }) => {
  // Mostrar modal para seleccionar rival
  showDuelModal({
    onSelectTarget: (targetId: string) => {
      socket.emit('client:game:action', {
        lobbyCode: currentLobbyCode,
        actionType: 'RESOLVE_DUEL',
        payload: { targetId }
      });
    }
  });
});
```

---

### `server:game:minigame_start`
Dos jugadores entran en un conflicto (desempate o duelo de dados). La partida queda **bloqueada** hasta que el frontend responda con el resultado.  
**Destino:** Room `lobbyCode` — todos los jugadores

```ts
{
  player1: string;    // userId del primer jugador
  player2: string;    // userId del segundo jugador  
  type: 0 | 1 | 2;   // Tipo de minijuego (3 tipos disponibles, acordados con diseño)
  duration: number;   // Duración en ms (actualmente 15000)
  isDuel: boolean;    // true = duelo de casilla | false = desempate por posición
}
```

```ts
socket.on('server:game:minigame_start', ({ player1, player2, type, duration, isDuel }) => {
  const amIInvolved = player1 === myUserId || player2 === myUserId;

  if (amIInvolved) {
    // Mostrar el minijuego interactivo
    renderMinigame({ type, duration, myId: myUserId, opponentId: getOpponent(player1, player2) });
  } else {
    // Mostrar banner "Duelo en curso..." a los espectadores
    showDuelSpectatorBanner(player1, player2);
  }
});
```

> ⚠️ **La partida está BLOQUEADA** mientras `isMinigameActive === true` en el estado. El servidor rechaza cualquier `client:game:action` (excepto reconexiones) hasta que el minijuego termine.

> ⏱️ Si el frontend no responde en **20 segundos**, el backend cancela el minijuego automáticamente y emite `server:game:special_event` con `effect: 'CONFLICT_CANCELLED'`.

#### Cómo reportar el resultado del minijuego

El resultado del minijuego **no se envía mediante `client:game:action`**. El backend tiene un endpoint socket interno para `submitConflictResult`. Actualmente se llama desde el worker de BullMQ o el propio websocket. Consultar con backend cómo está expuesto el resultado del minijuego al cliente.

---

### `server:game:deck_reshuffled`
El mazo central se agotó y se reconstruyó con los descartes. Mostrar animación.  
**Destino:** Room `lobbyCode`

```ts
{}   // Payload vacío
```

```ts
socket.on('server:game:deck_reshuffled', () => {
  showDeckReshuffleAnimation();
});
```

---

### `server:game:star_spawned`
Ha aparecido una estrella fugaz en pantalla.  
**Destino:** Room `lobbyCode`

```ts
{
  starId: string;        // Identificador único (ej: "star_1712580000000")
  path: {
    start: { x: number; y: number };  // % del viewport (0–100)
    end:   { x: number; y: number };
  };
  duration: number;      // Milisegundos de vida (2000–4000 ms)
}
```

```ts
socket.on('server:game:star_spawned', ({ starId, path, duration }) => {
  animateStar(path, duration);
  // El primer jugador en pulsar emite client:game:claim_star
  // Si nadie la reclama, se cancela automáticamente al expirar
});
```

---

### `server:game:star_claimed`
Alguien capturó la estrella.  
**Destino:** Room `lobbyCode`

```ts
{
  winnerId: string;                    // userId del jugador que la capturó
  newScores: Record<string, number>;   // Puntuaciones actualizadas con el +3 incluido
}
```

```ts
socket.on('server:game:star_claimed', ({ winnerId, newScores }) => {
  hideStar();
  updateScoreboard(newScores);
  showToast(`¡${winnerId} ha capturado la estrella! +3 puntos`);
});
```

---

### `server:game:ended`
La partida ha terminado. Llega tras `phase === 'FINISHED'`.  
**Destino:** Room `lobbyCode`

```ts
{
  ranking: Array<{
    playerId: string;
    points: number;
    place: number;         // 1 = ganador
    coinsEarned: number;   // Monedas ganadas según la tabla de recompensas
  }>;
  error?: string;          // Solo si hubo problema guardando estadísticas (la partida sí terminó)
}
```

```ts
socket.on('server:game:ended', ({ ranking }) => {
  showEndScreen(ranking);
  // Después llegará server:economy:wallet_updated con el nuevo saldo
});
```

---

### `server:economy:wallet_updated`
El saldo de monedas del jugador ha cambiado tras el fin de la partida.  
**Destino:** Room `userId` — cada jugador recibe el **suyo propio**

```ts
{ balance: number }   // Nuevo saldo total de monedas
```

```ts
socket.on('server:economy:wallet_updated', ({ balance }) => {
  updateWalletDisplay(balance);
});
```

---

### `server:game:error`
Error de validación o lógica de juego.  
**Destino:** Solo el socket emisor

```ts
{ message: string }
```

---

### `server:error`
Error genérico del servidor (formato inválido, acción no permitida, etc.).  
**Destino:** Solo el socket emisor

```ts
{ message: string; code?: string }
```

**Mensajes típicos en el contexto de juego:**

| Mensaje | Causa |
|---|---|
| `'Formato de acción inválido'` | El payload no cumple el schema Zod (lobbyCode ≠ 4 chars, etc.) |
| `'No autenticado'` | El socket no tiene `userId` (muy raro, fallo de auth) |
| `'Partida no encontrada o expirada.'` | La partida no existe en Redis |
| `'Hay un conflicto en curso. Espera a que termine el minijuego.'` | Acción enviada mientras `isMinigameActive === true` |

---

## 7. Modo STANDARD — Máquina de estados

```
                ┌─────────────────────────────────────────────────────┐
                │               RONDA ESTÁNDAR (DIXIT)                │
                │                                                     │
GAME:STARTED ──► STORYTELLING ──(SEND_STORY)──► SUBMISSION           │
                     ▲                              │                  │
                     │                   (SUBMIT_CARD × todos)        │
                     │                              ▼                  │
              NEXT_ROUND ◄──── SCORING ◄──── VOTING                   │
                     │             │      (CAST_VOTE × todos)         │
                     │      (puntuación,                              │
                     │       si alguien ≥42 → FINISHED)               │
                     └─────────────────────────────────────────────────┘
```

### Descripción de cada fase

#### `STORYTELLING`
- El `currentRound.storytellerId` rota entre todos los jugadores.
- Solo el storyteller puede emitir `SEND_STORY`.
- El resto de jugadores ve la pista pero no puede hacer nada todavía.
- Timeout: **60 segundos** — el worker juega una carta aleatoria por él si no actúa.

#### `SUBMISSION`
- El storyteller **no** participa (ya jugó su carta).
- Cada jugador, excepto el storyteller, debe emitir `SUBMIT_CARD` con una carta de su mano.
- Cuando todos enviaron → avanza automáticamente a `VOTING`.
- Timeout: **45 segundos** — el worker envía una carta aleatoria por los AFK.

#### `VOTING`
- Se muestran todas las cartas de la mesa (`boardCards`) mezcladas — sin indicar quién jugó cuál.
- Cada no-storyteller vota con `CAST_VOTE` por la carta que cree que es del storyteller.
- El storyteller **no puede votar su propia carta**.
- Cuando todos votaron → avanza automáticamente a `SCORING`.
- Timeout: **45 segundos** — el worker vota aleatoriamente por los AFK.

#### `SCORING`
- Se calculan y muestran los puntos de la ronda.
- Cualquier jugador puede emitir `NEXT_ROUND` (recomendado: el host o automático).
- Timeout: **10 segundos** — el worker llama a `NEXT_ROUND` automáticamente.

#### `FINISHED`
- Se alcanza cuando un jugador llega a **42 puntos** (`MAX_SCORE`).
- El servidor emite `server:game:ended` automáticamente.

---

## 8. Modo STELLA — Máquina de estados

```
GAME:STARTED ──► STELLA_WORD_REVEAL
                       │
               (palabra visible para todos)
                       │
               STELLA_MARKING  ──(STELLA_SUBMIT_MARKS × todos)──►  STELLA_REVEAL
                                                                         │
                                                              (STELLA_REVEAL_MARK, turno a turno)
                                                              (currentScoutId rota)
                                                                         │
                                                                      SCORING
                                                                         │
                                                          ┌──────────────┴──────────────────┐
                                                   si alguien ≥30                      si no
                                                      FINISHED                  STELLA_WORD_REVEAL
                                                                                  (nueva ronda)
```

### Descripción de cada fase Stella

#### `STELLA_WORD_REVEAL`
- Se revela la `currentRound.word`.
- El frontend debe mostrar la palabra clave y las 15 `boardCards`.
- Avanza automáticamente tras un breve delay (el backend controla esto).

#### `STELLA_MARKING`
- Cada jugador selecciona en secreto las cartas del tablero que asocia a la palabra.
- El jugador emite `STELLA_SUBMIT_MARKS` con el array de `cardIds`.
- Cuando todos envían sus marcas → avanza a `STELLA_REVEAL`.
- Las marcas son **privadas** hasta la fase de revelación.

#### `STELLA_REVEAL`
- Los jugadores revelan sus marcas una por una.
- El `currentScoutId` indica quién tiene el turno de revelar.
- El scout activo emite `STELLA_REVEAL_MARK` con un `cardId`.
- Si la carta ya estaba revelada → **acierto** (chispa). Si no → **caída**.
- Un jugador que "cae" queda en `fallenPlayers` para esa ronda.
- El `inTheDarkPlayerId` es el jugador que marcó más cartas que los demás — penaliza extra si cae.

#### `SCORING` (Stella)
- Se suman los puntos de la ronda a los globales.
- Se muestra el marcador.
- `NEXT_ROUND` avanza al siguiente ciclo.

---

## 9. Tablero — Casillas especiales

`MAX_SCORE = 42` (meta del tablero). Los puntos de los jugadores representan su **posición en el tablero**.

| Posición | Nombre       | Efecto                                                                                          |
|----------|--------------|-------------------------------------------------------------------------------------------------|
| 5        | IMPAR        | Según orden de llegada: 1º→+1, 2º→-1, 3º→+2, 4º→-2… (solo cuenta la primera vez)             |
| 7        | PAR          | Según orden de llegada: 1º→-1, 2º→+1, 3º→-2, 4º→+2… (solo cuenta la primera vez)             |
| 9        | IMPAR        | Igual que posición 5                                                                            |
| 11       | PAR          | Igual que posición 7                                                                            |
| 15       | BONUS RANDOM | ±(1–3) cartas en mano durante 2 rondas (STANDARD). Puntos en STELLA.                           |
| 18       | SHUFFLE      | STANDARD: descarta tu mano y roba cartas nuevas. STELLA: intercambia puntuación con un rival aleatorio. |
| 21       | BONUS RANDOM | Igual que posición 15                                                                           |
| 25       | DUELO ⚔️     | El servidor emite `server:game:duel_available` al jugador que aterrizó                         |
| 27       | EQUILIBRIO ⭐ | Cada jugador gana N puntos según su puesto actual en el ranking (1º gana 1, 2º gana 2…)       |
| 31       | BONUS RANDOM | Igual que posición 15                                                                           |
| 34       | SHUFFLE      | Igual que posición 18                                                                           |
| 37       | BONUS RANDOM | Igual que posición 15                                                                           |
| 40       | DUELO ⚔️     | Igual que posición 25                                                                           |
| 42       | META 🏁      | `phase → FINISHED`                                                                             |

> 📌 Las casillas IMPAR/PAR usan `boardRegistry` para recordar quién pasó ya. Un jugador solo recibe el efecto la primera vez que pasa por cada casilla.

---

## 10. Minijuegos y duelos

Hay dos contextos en los que se disparan minijuegos 1 vs 1:

### Desempate automático (dos jugadores en la misma posición)
- Se detecta automáticamente cuando un jugador aterriza en la misma puntuación que otro.
- `isDuel: false` en `server:game:minigame_start`.
- **Resultado:** Ganador +1 punto, perdedor ±0.

### Duelo de casilla (posiciones 25 y 40)
- El jugador que cae en la casilla recibe `server:game:duel_available` en su room privada.
- Debe elegir a su rival con `actionType: 'RESOLVE_DUEL'` y `payload: { targetId }`.
- `isDuel: true` en `server:game:minigame_start`.
- **Resultado:** Ganador +2 puntos, perdedor -2 puntos (mínimo 0).

### Durante el minijuego

Mientras `isMinigameActive === true`:
- El servidor **rechaza** cualquier `client:game:action` normal.
- Si un jugador del minijuego se desconecta, el rival gana automáticamente.
- Si el frontend no reporta resultado en **20 segundos**, el backend cancela sin puntuar y emite `CONFLICT_CANCELLED`.

### Tipos de minijuego

| `type` | Descripción (acordado con diseño/Samu) |
|--------|----------------------------------------|
| `0`    | Tipo 0 (definido por el equipo de diseño) |
| `1`    | Tipo 1 |
| `2`    | Tipo 2 |

> 📌 El tipo se asigna aleatoriamente (`Math.floor(Math.random() * 3)`). Los 3 tipos comparten la misma duración de 15 segundos.

---

## 11. Estrella fugaz

Mecánica de bonus donde aparece una estrella que el **primer jugador en clicar** gana +3 puntos.

### Flujo

```
cliente emite client:game:trigger_star
         │
         ▼
Servidor verifica que no hay ya una estrella activa
         │
         ├─ Si ya hay una → no hace nada (devuelve [])
         └─ Si no → activa la estrella
              │
              ▼
     server:game:star_spawned (a toda la sala)
              │
     [Frontend anima la estrella durante `duration` ms]
              │
     Cliente clica → emite client:game:claim_star
              │
         ┌───┴──────────────────────────────┐
         │ ¿Llegó antes de starExpiresAt?   │
         ├─ Sí → server:game:star_claimed   │
         └─ No → [] (click tarde, sin efecto)│
              │                              │
     Si nadie clica → BullMQ expira la estrella automáticamente
```

### Eventos asociados

```ts
// Activar estrella manualmente
socket.emit('client:game:trigger_star', { lobbyCode: 'ABCD' });

// Reclamar la estrella (al clicar)
socket.emit('client:game:claim_star', { lobbyCode: 'ABCD' });

// Estrella aparece
socket.on('server:game:star_spawned', ({ starId, path, duration }) => { ... });

// Alguien la capturó
socket.on('server:game:star_claimed', ({ winnerId, newScores }) => { ... });
```

---

## 12. Fin de partida y recompensas

Cuando la fase llega a `FINISHED` (alguien alcanzó 42 puntos en STANDARD o 30 en STELLA), el backend:

1. Calcula el **ranking** final ordenado por puntuación
2. Persiste los resultados en la base de datos (statisticas de partida)
3. Distribuye **monedas** según la tabla de recompensas
4. Emite `server:game:ended` a toda la sala
5. Emite `server:economy:wallet_updated` a cada jugador en su room privada

### Tabla de recompensas de monedas

| Puesto | Monedas ganadas |
|--------|-----------------|
| 1º     | 50 monedas      |
| 2º     | 35 monedas      |
| 3º     | 25 monedas      |
| 4º     | 15 monedas      |
| 5º+    | 10 monedas      |

### Estructura del payload `server:game:ended`

```ts
{
  ranking: [
    { playerId: 'u_1', points: 42, place: 1, coinsEarned: 50 },
    { playerId: 'u_2', points: 35, place: 2, coinsEarned: 35 },
    { playerId: 'u_3', points: 20, place: 3, coinsEarned: 25 },
    { playerId: 'u_4', points: 15, place: 4, coinsEarned: 15 },
  ]
}
```

---

## 13. Timeouts automáticos (BullMQ)

El backend gestiona timeouts de fase mediante un worker de BullMQ. El frontend **no necesita implementar ningún timer**; los timeouts son completamente transparentes.

| Fase          | Timeout | Acción automática                                             |
|---------------|---------|---------------------------------------------------------------|
| `STORYTELLING`| 60 s    | El worker juega una carta aleatoria como storyteller          |
| `SUBMISSION`  | 45 s    | El worker envía una carta aleatoria por cada jugador AFK      |
| `VOTING`      | 45 s    | El worker vota aleatoriamente por cada jugador AFK            |
| `SCORING`     | 10 s    | El worker llama a `NEXT_ROUND` automáticamente                |
| Minijuego     | 20 s    | El worker cancela el conflicto (`CONFLICT_CANCELLED`)         |
| Estrella      | 2–4 s   | El worker desactiva la estrella si nadie la reclamó           |
| AFK general   | 30 min  | El worker expulsa al jugador inactivo de la partida           |

> ✅ Los timeouts producen exactamente los mismos eventos socket que si el jugador hubiera actuado. El frontend no necesita distinguir si la acción vino del usuario o del worker.

---

## 14. Diagramas de flujo

### Turno completo modo STANDARD

```
Storyteller                     Backend                    Resto de jugadores
     │                             │                              │
     │── SEND_STORY ──────────────►│                              │
     │   { cardId, clue }          │  → fase: SUBMISSION         │
     │                             │                              │
     │◄─ state_updated ────────────┼─────────────────────────────►│
     │◄─ private_hand ─────────────│  (solo storyteller)          │
     │   (carta jugada se va)      │                              │
     │                             │                              │
     │                        [resto envían SUBMIT_CARD]          │
     │                             │◄──────────────────────────── │
     │                             │  → fase: VOTING             │
     │◄─ state_updated (boardCards randomizadas) ────────────────►│
     │                             │                              │
     │                        [resto emiten CAST_VOTE]           │
     │                             │◄──────────────────────────── │
     │                             │  → fase: SCORING            │
     │◄─ state_updated (scores) ───┼─────────────────────────────►│
     │                             │                              │
     │                        [NEXT_ROUND]                        │
     │◄─ state_updated (fase: STORYTELLING, nuevo storyteller) ──►│
     │◄─ private_hand (nuevas cartas) ─────────────────────────── │
```

### Desempate por posición

```
JugadorA y JugadorB aterrizan en la misma posición
                    │
                    ▼
    server:game:minigame_start (a toda la sala)
    { player1: A, player2: B, type: 1, duration: 15000, isDuel: false }
                    │
         [A y B juegan el minijuego]
         [Resto ven banner "Duelo en curso"]
                    │
    [Frontend reporta resultado — mecanismo por definir con backend]
                    │
    server:game:special_event { effect: 'CONFLICT_RESOLVED', message: ... }
    server:game:state_updated (scores actualizados, isMinigameActive: false)
```

---

## 15. Referencia rápida de eventos

### Cliente → Servidor (juego)

| Evento                      | Payload                                                     |
|-----------------------------|-------------------------------------------------------------|
| `client:game:action`        | `{ lobbyCode, actionType, payload? }`                       |
| `client:game:trigger_star`  | `{ lobbyCode }`                                             |
| `client:game:claim_star`    | `{ lobbyCode }`                                             |
| `client:game:end`           | `{ lobbyCode }`                                             |

### Servidor → Cliente (juego)

| Evento                           | Destino          | Cuándo llega                                   |
|----------------------------------|------------------|------------------------------------------------|
| `server:game:started`            | Room `lobbyCode` | Partida arranca (una sola vez)                 |
| `server:game:state_updated`      | Room `lobbyCode` | Tras cada acción o timeout                     |
| `server:game:private_hand`       | Room `userId`    | Inicio, NEXT_ROUND, SHUFFLE, reconexión        |
| `server:game:special_event`      | Room `lobbyCode` | Casilla especial, minijuego resuelto/cancelado |
| `server:game:duel_available`     | Room `userId`    | Solo al jugador que cayó en casilla de duelo   |
| `server:game:minigame_start`     | Room `lobbyCode` | Inicio de desempate o duelo                    |
| `server:game:deck_reshuffled`    | Room `lobbyCode` | El mazo se agotó y se rebarajó                |
| `server:game:star_spawned`       | Room `lobbyCode` | Estrella fugaz aparece                         |
| `server:game:star_claimed`       | Room `lobbyCode` | Alguien capturó la estrella                    |
| `server:game:ended`              | Room `lobbyCode` | Fase FINISHED — ranking y monedas              |
| `server:economy:wallet_updated`  | Room `userId`    | Saldo actualizado tras fin de partida          |
| `server:game:error`              | Solo el emisor   | Error específico de juego                      |
| `server:error`                   | Solo el emisor   | Error genérico (formato, auth, etc.)           |

---

## 16. Checklist de integración

```
☐ Escuchar server:game:started → cargar tablero y navegar a la pantalla de juego
☐ Escuchar server:game:private_hand SIEMPRE y actualizar la mano sin condiciones
☐ Usar server:game:state_updated como única fuente de verdad para renderizar el estado
☐ Comprobar state.phase en cada state_updated y renderizar la UI correspondiente
☐ Comprobar state.isMinigameActive — si true, deshabilitar acciones de juego en la UI
☐ Solo mostrar "Enviar pista" si myUserId === state.currentRound.storytellerId
☐ No permitir votar por la propia carta (cardId filtrado en el frontend también)
☐ Mostrar botón "Siguiente ronda" en fase SCORING (no bloqueante, el worker la avanza sola)
☐ Manejar server:game:duel_available → mostrar modal de selección de rival
☐ Al recibir server:game:minigame_start — mostrar minijuego si soy player1 o player2, banner al resto
☐ Escuchar server:game:star_spawned → animar estrella + permitir clic → emit claim_star
☐ Escuchar server:game:ended → mostrar pantalla de resultados con ranking y monedas
☐ Escuchar server:economy:wallet_updated → actualizar el widget del monedero
☐ Identificar siempre al jugador por userId del JWT, nunca por socket.id
☐ No implementar timers propios — los timeouts de fase son automáticos en el servidor
```

---

*Generado a partir del código fuente el 2026-04-16. Para la gestión de la conexión y reconexión ver `sockets_conexion_auth_reconexion_sesion.md`. Para la sala de espera ver `sockets_lobby.md`.*
