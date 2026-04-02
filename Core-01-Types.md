# Arquitectura y Estado del Juego (Dixit & Stella)

Este documento describe la estructura de datos y el modelo de acciones utilizados para gestionar el estado del juego en el backend. El sistema soporta dos modos de juego (**Standard Dixit** y **Stella: Dixit Universe**) y está diseñado para integrarse con un motor basado en el **Patrón Strategy**.

> [!NOTE]
> Para más información de los atributos exactos de las estructuras y atributos de los datos del juego, consultad `/src/shared/types/game.types.ts`, está bastante comentado para determinar qué información te pasan los sockets algunas veces en el campo `data:`. La información enviada a través de ellos, es tratada para eliminar datos que el frontend no tiene que conocer (como cartas de los demás jugadores).

## 🏗️ Visión General de la Arquitectura

El motor de juego utiliza un enfoque basado en eventos (similar a Redux o a la arquitectura CQRS). El estado global (`GameState`) se actualiza procesando acciones (`GameAction`) a través de estrategias específicas de cada modo de juego.

Para garantizar la seguridad de tipos, utilizamos **Uniones Discriminadas** de TypeScript. Esto asegura que el compilador sepa exactamente qué propiedades existen en el estado y qué acciones son válidas dependiendo del modo de juego actual.

## 📦 Modelo de Estado (`GameState`)

El estado del juego está dividido en un estado base compartido y estados específicos para cada modo.

### Estado Base (`BaseGameState`)

Contiene la información común a cualquier partida, independientemente del modo:

  * **Gestión de jugadores:** `players`, `disconnectedPlayers`.
  * **Estado general:** `lobbyCode`, `status`, `winners`, `scores`.
  * **Cartas globales:** `hands`, `centralDeck`, `discardPile`.

### Modos de Juego y Fases

El tipo `GameState` se bifurca dependiendo de la propiedad `mode`:

| Modo | Interfaces | Fases | Descripción de la Ronda |
| :--- | :--- | :--- | :--- |
| **STANDARD** | `StandardGameState`<br>`StandardRound` | `STORYTELLING`, `SUBMISSION`, `VOTING`, `SCORING`, `FINISHED` | Un *Cuentacuentos* da una pista. Los demás eligen cartas. Todos votan por la carta original. |
| **STELLA** | `StellaGameState`<br>`StellaRound` | `STELLA_WORD_REVEAL`, `STELLA_MARKING`, `STELLA_REVEAL`, `SCORING`, `FINISHED` | Se revela una palabra clave. Todos marcan en secreto cartas de un tablero de 15. Luego se revelan progresivamente. |

## 🕹️ Sistema de Acciones (`GameAction`)

Las acciones son objetos que describen un evento que ocurre en el juego. Se dividen en tres categorías principales mediante la propiedad `type`.

### Acciones Globales

Aplicables en cualquier momento o estado de la partida:

  * `INIT_GAME`: Inicializa la partida y los mazos.
  * `DISCONNECT_PLAYER` / `RECONNECT_PLAYER`: Gestión de resiliencia de red.
  * `NEXT_ROUND`: Limpia la mesa y avanza los turnos.
  * `CHANGE_MODE`: Cambia las reglas del motor (normalmente ejecutado en el Lobby).

### Acciones Standard (Dixit)

Solo procesables cuando `mode === 'STANDARD'`:

  * `SEND_STORY`: El cuentacuentos envía su carta y su pista.
  * `SUBMIT_CARD`: Los jugadores envían la carta que mejor encaje con la pista.
  * `CAST_VOTE`: Los jugadores votan por la que creen que es la carta del cuentacuentos.

### Acciones Stella

Solo procesables cuando `mode === 'STELLA'`:

  * `STELLA_SUBMIT_MARKS`: Los jugadores envían su lista secreta de IDs de cartas marcadas.
  * `STELLA_REVEAL_MARK`: Un jugador (`currentScoutId`) revela una de sus marcas en el tablero.

## ⚙️ Integración con el Patrón Strategy

El tipado facilita la inyección de dependencias en el motor principal. Un despachador de acciones (Action Dispatcher) evaluará el estado actual y delegará la lógica a la estrategia correspondiente:

```typescript
// Ejemplo conceptual de implementación
interface GameModeStrategy {
  processAction(state: GameState, action: GameAction): GameState;
}

class StandardEngine implements GameModeStrategy {
  processAction(state: StandardGameState, action: GameAction): StandardGameState {
    // Lógica específica de Dixit clásico
  }
}

class StellaEngine implements GameModeStrategy {
  processAction(state: StellaGameState, action: GameAction): StellaGameState {
    // Lógica específica de Stella
  }
}
```

*Gracias a las Uniones Discriminadas, si intentamos pasar una acción `CAST_VOTE` al `StellaEngine`, la estrategia lo rechazará o TypeScript levantará alertas en tiempo de desarrollo.*
