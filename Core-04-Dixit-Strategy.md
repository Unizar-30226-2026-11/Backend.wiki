# Estrategia: Dixit Clásico (`StandardStrategy`)

La clase `StandardStrategy` implementa las reglas tradicionales del juego de mesa Dixit. Se encarga de validar las acciones de los jugadores, gestionar el avance de las rondas y calcular las puntuaciones al final de cada turno.

## 🔄 Flujo de Fases (Máquina de Estados)

El modo estándar sigue un ciclo de vida lineal y estricto dentro de una misma ronda. La estrategia bloquea cualquier acción que no corresponda a la fase actual.

### 1. Narración (`STORYTELLING`)
* **Actor principal:** El Narrador (*Storyteller*).
* **Acción esperada:** `SEND_STORY`.
* **Lógica:** El narrador elige una carta de su mano y envía una pista (`clue`). La carta se retira de su mano y se registra como su jugada. La fase avanza inmediatamente a `SUBMISSION`.

### 2. Envío de Cartas (`SUBMISSION`)
* **Actores:** Todos los jugadores activos (excepto el narrador).
* **Acción esperada:** `SUBMIT_CARD`.
* **Lógica:** Cada jugador elige una carta de su mano que encaje con la pista del narrador. Una vez que todos los jugadores activos han enviado su carta, la estrategia baraja aleatoriamente todas las cartas jugadas para ocultar a sus dueños y las coloca en la mesa (`boardCards`). La fase avanza a `VOTING`.

### 3. Votación (`VOTING`)
* **Actores:** Todos los jugadores activos (excepto el narrador).
* **Acción esperada:** `CAST_VOTE`.
* **Reglas de validación:** Un jugador no puede votar por su propia carta y la carta votada debe existir en la mesa.
* **Lógica:** Una vez que todos han votado, la estrategia calcula las puntuaciones y verifica si alguien ha alcanzado la condición de victoria. Si hay ganador, pasa a `FINISHED`; si no, pasa a `SCORING`.

## 🏆 Sistema de Puntuación (`calculateScores`)

Las reglas de puntuación de Dixit están programadas para premiar el equilibrio en la pista del narrador. La estrategia evalúa los votos y distribuye los puntos de la siguiente manera:

* **Condición Extrema (Todos o Ninguno aciertan):**
  * El narrador recibe **0 puntos**.
  * El resto de los jugadores recibe **2 puntos**.
* **Condición Normal (Al menos uno, pero no todos aciertan):**
  * El narrador recibe **3 puntos**.
  * Los jugadores que acertaron la carta del narrador reciben **3 puntos**.
* **Puntos de Engaño (Bonus):**
  * Cualquier jugador (excepto el narrador) recibe **1 punto extra** por cada voto que reciba su carta falsa.

*Nota: La partida termina cuando uno o más jugadores alcanzan o superan los 30 puntos al final de una ronda.*

## ♻️ Preparación de Turno (`handleNextRound`)

Al llamar a la acción `NEXT_ROUND`, la estrategia prepara el tablero para el siguiente turno:

1. **Limpieza de Mesa:** Envía todas las cartas jugadas en la ronda anterior a la pila de descartes (`discardPile`).
2. **Reshuffle de Mazo:** Si el mazo central (`centralDeck`) no tiene suficientes cartas para reponer las manos, se fusiona con la pila de descartes y se vuelve a barajar.
3. **Robo de Cartas:** Rellena las manos de todos los jugadores activos hasta que vuelvan a tener 6 cartas.
4. **Rotación de Roles:** Asigna el rol de Narrador al siguiente jugador en la lista, saltándose automáticamente a los jugadores que estén en estado `disconnectedPlayers`.
5. **Reinicio de Ronda:** Limpia las pistas, los votos y devuelve la fase a `STORYTELLING`.
