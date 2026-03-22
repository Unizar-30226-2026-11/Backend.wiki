# Contrato de Estrategias (`GameModeStrategy`)

Para que el motor principal (`DixitEngine`) pueda soportar múltiples modos de juego sin convertirse en un archivo gigantesco e inmanejable, utilizamos el **Patrón de Diseño Strategy** (Estrategia).

Este patrón nos permite encapsular la lógica de cada modo de juego en su propia clase, asegurando que todas cumplan con un mismo "contrato" o interfaz. De esta manera, el motor principal no necesita saber *cómo* se juega a Dixit o a Stella; solo necesita saber *a quién* preguntarle qué hacer con cada acción.

## 📐 Diagrama de Arquitectura (Patrón Strategy)

A continuación se ilustra la relación estructural entre el motor, la interfaz y las implementaciones concretas:

```mermaid
classDiagram
    direction TB
    class DixitEngine {
        -strategies: Record~GameMode, GameModeStrategy~
        +transition(currentState, action): GameState
        -handleInitGame(state, action)
        -handleChangeMode(state, action)
    }

    class GameModeStrategy {
        <<interface>>
        +transition(state, action): GameState
        +handleNextRound(state): GameState
    }

    class StandardStrategy {
        +transition(state, action): GameState
        +handleNextRound(state): GameState
    }

    class StellaStrategy {
        +transition(state, action): GameState
        +handleNextRound(state): GameState
    }

    DixitEngine --> GameModeStrategy : "Delega acciones a"
    GameModeStrategy <|.. StandardStrategy : "Implementa"
    GameModeStrategy <|.. StellaStrategy : "Implementa"
```

## 📜 El Contrato: `GameModeStrategy`

Cualquier modo de juego actual o futuro debe implementar estrictamente esta interfaz. Consta de dos métodos fundamentales:

### 1. `transition(state: GameState, action: GameAction): GameState`
Es el núcleo funcional de la estrategia. Actúa como un *reducer* puro.
* **Responsabilidad:** Recibir el estado actual y la acción del usuario, aplicar las reglas específicas del modo de juego, y devolver un nuevo estado inmutable.
* **Validación:** Cada estrategia es responsable de lanzar errores si recibe una acción que no le pertenece (por ejemplo, si la estrategia `StandardStrategy` recibe una acción `STELLA_SUBMIT_MARKS`).
* **Fases:** Aquí se gestiona la lógica para avanzar entre las fases internas del modo (ej. pasar de `STORYTELLING` a `SUBMISSION`).

### 2. `handleNextRound(state: GameState): GameState`
Es el método de preparación y configuración de turnos.
* **Responsabilidad:** Preparar el estado para la siguiente ronda. Esto implica limpiar la mesa, robar nuevas cartas del mazo central para rellenar las manos de los jugadores, y rotar los roles (como el *Cuentacuentos* o el *Scout*).
* **Hot-Swapping (Cambio en caliente):** Este método es crucial para la funcionalidad de cambiar de modo de juego a mitad de partida. Cuando el `DixitEngine` recibe la acción `CHANGE_MODE`, cambia la propiedad `state.mode` y llama a este método en la *nueva* estrategia para que inicialice su primera ronda correctamente.
