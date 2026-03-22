# Motor Principal (DixitEngine)

El `DixitEngine` actúa como el **cerebro central** y el punto de entrada de nuestro backend. Implementa el contexto del **Patrón Strategy**, evaluando cada acción entrante y decidiendo si debe procesarla a nivel global o delegarla a la estrategia del modo de juego actual (Standard o Stella).

## 🚀 Conceptos Clave

* **Inmutabilidad:** El motor nunca modifica el estado actual directamente. Recibe un estado, lo clona, aplica las mutaciones sobre el clon y devuelve un estado completamente nuevo.
* **Enrutamiento Inteligente:** Separa las responsabilidades. El motor gestiona quién está conectado y qué modo se está jugando; las estrategias (`StandardStrategy`, `StellaStrategy`) gestionan las reglas del juego.
* **Resiliencia:** Maneja las desconexiones y reconexiones en tiempo real, actualizando la lista global e informando a la estrategia activa por si debe pausar o reanudar la partida.

## 🛠️ Métodos Principales

### `transition(currentState, action)`
Es la única función pública del motor y actúa como un *reducer*.
1.  Clona el estado para garantizar la inmutabilidad.
2.  Intercepta las acciones globales (`INIT_GAME`, `CHANGE_MODE`, `DISCONNECT_PLAYER`, `RECONNECT_PLAYER`).
3.  Si es una acción de juego (`SEND_STORY`, `CAST_VOTE`, etc.), busca en el diccionario de estrategias (`this.strategies`) la que corresponde al `state.mode` y le pasa la acción.

### Gestión Global (Métodos Privados)

* **`handleInitGame`**: Transforma el estado de la sala de espera (Lobby) en una partida activa.
    * Valida que haya al menos 4 jugadores y suficientes cartas.
    * Aplica el algoritmo de barajado **Fisher-Yates** al mazo central.
    * Reparte 6 cartas a cada jugador y establece las puntuaciones a 0.
    * Delega en la estrategia activa la creación de la primera ronda.
* **`handleChangeMode`**: Permite cambiar entre Dixit Standard y Stella sin perder los puntos ni los jugadores.
    * **Regla de seguridad:** Solo permite el cambio si la ronda actual ha terminado (fase `SCORING` o `FINISHED`).
    * Limpia la mesa enviando las cartas jugadas a la pila de descartes antes de arrancar el nuevo modo.
* **`handleDisconnect` / `handleReconnect`**: Mantienen actualizada la lista `state.disconnectedPlayers`. Tras actualizarla, devuelven el control a la estrategia del juego para que decida si, por ejemplo, se debe forzar el avance de turno porque el jugador desconectado era el único que faltaba por votar.

## 🧩 Flujo de Ejecución (Ejemplo)

1. El servidor recibe una acción: `{ type: 'SUBMIT_CARD', playerId: 'user1', payload: { cardId: 42 } }`.
2. Llama a `DixitEngine.transition(estadoActual, accion)`.
3. El motor ve que no es una acción de red ni de inicialización.
4. Lee `estadoActual.mode` (ej. `'STANDARD'`).
5. Ejecuta `StandardStrategy.transition(estadoClonado, accion)`.
6. Devuelve el nuevo estado al servidor para que lo emita por WebSockets.
