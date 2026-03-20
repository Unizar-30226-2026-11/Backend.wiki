# Motor de Juego Dixit (DixitEngine)

El `DixitEngine` es el núcleo lógico de la aplicación. Funciona como una máquina de estados finitos basada en el patrón Redux (Reducer): recibe un estado inmutable (`GameState`) y una acción (`GameAction`), procesa las reglas de negocio del juego de mesa Dixit, y devuelve un estado completamente nuevo.

## 🏗️ Conceptos Básicos

El motor no maneja bases de datos ni conexiones de red (WebSockets). Su única responsabilidad es **garantizar que las reglas del juego se cumplan** y calcular el progreso de la partida.

* **Estado (`GameState`)**: La "foto" actual de la partida. Incluye quién juega, sus manos, la fase actual, los puntos y el estado de la mesa.
  * *Nota para Frontend*: El estado separa las cartas jugadas en dos estructuras para evitar trampas: `playedCards` (un diccionario que mapea qué jugador tiró qué carta, útil para el backend/cálculos) y `boardCards` (un array ciego y barajado que es el que el frontend debe usar para mostrar las cartas en la mesa).
* **Acciones (`GameAction`)**: Los "eventos" que disparan los jugadores o el sistema (ej. `SEND_STORY`, `CAST_VOTE`).
* **Transición (`transition`)**: El único punto de entrada público del motor. Intercepta la acción, deriva al manejador correspondiente y devuelve el nuevo estado.

---

## 🔄 Flujo de la Ronda (Fases)

El juego se divide en cinco fases estrictas. El motor bloquea cualquier acción que no corresponda a la fase en curso.

### 1. `STORYTELLING` (Narración)
* **Actor activo**: Solo el Cuentacuentos (Storyteller).
* **Acción permitida**: `SEND_STORY`
* **Qué ocurre**: El cuentacuentos elige una carta de su mano en secreto y proporciona una pista (una frase, palabra, sonido). El motor retira la carta de su mano, la registra internamente y avanza la fase.

### 2. `SUBMISSION` (Envío de cartas falsas)
* **Actores activos**: Todos los jugadores **excepto** el cuentacuentos.
* **Acción permitida**: `SUBMIT_CARD`
* **Qué ocurre**: Cada jugador elige una carta de su mano que crea que se adapta a la pista del cuentacuentos para engañar a los demás. 
* **Transición y Anonimato**: Cuando el número de cartas jugadas es igual al total de jugadores, el motor extrae los valores de `playedCards`, los **baraja de forma aleatoria**, y los expone en el array `boardCards`. El motor avanza automáticamente a la fase de votación. **El frontend debe usar exclusivamente `boardCards`** para renderizar la mesa, garantizando que nadie sepa de quién es cada carta.

### 3. `VOTING` (Votación)
* **Actores activos**: Todos los jugadores **excepto** el cuentacuentos.
* **Acción permitida**: `CAST_VOTE`
* **Reglas**: Un jugador no puede votar por su propia carta ni por cartas que no estén en la mesa.
* **Qué ocurre**: Los jugadores intentan adivinar cuál es la carta original del cuentacuentos. Cuando todos han emitido su voto, el motor calcula las puntuaciones y las aplica.
* **Transición y Regla de Victoria**: Tras sumar los puntos, el motor evalúa la condición de victoria oficial: si algún jugador **alcanza o supera los 30 puntos**, la partida termina inmediatamente saltando a la fase `FINISHED`. Si nadie llega a 30 puntos, se avanza a `SCORING`.

### 4. `SCORING` (Puntuación y Resolución)
* **Actor activo**: El sistema (Orquestador/Backend).
* **Acción permitida**: `NEXT_ROUND`
* **Qué ocurre**: Se reflejan los puntos ganados en el estado global (ver sección de Puntuación). Al lanzar la acción de siguiente ronda, el motor reparte una nueva carta a cada jugador desde el `centralDeck` (el array de la mano recupera las 6 cartas), limpia la mesa (`clue`, `boardCards`, `votes`), asigna el rol de cuentacuentos al siguiente jugador y vuelve a la fase de `STORYTELLING`. 

### 5. `FINISHED` (Fin de partida)
* La partida concluye y el estado se congela. Existen **dos condiciones** de las cuales el motor evalúa el fin de la partida:
  1. **Por Puntuación**: Un jugador alcanza o supera la marca de los 30 puntos en la fase de votación.
  2. **Por Agotamiento del Mazo**: El mazo central (`centralDeck`) se queda sin cartas al intentar repartir en la fase de transición `NEXT_ROUND`.
* En cualquiera de los casos, el frontend puede determinar al ganador o ganadores observando los valores del objeto `scores`.

---

## 🏆 Sistema de Puntuación (`calculateScores`)

La asignación de puntos en Dixit tiene condiciones muy específicas para penalizar tanto las pistas demasiado obvias como las demasiado crípticas. El motor las calcula automáticamente de la siguiente manera:

| Escenario | Puntos Cuentacuentos | Puntos Acertantes | Puntos Otros |
| :--- | :---: | :---: | :---: |
| **Aciertan TODOS o NINGUNO** (Pista muy obvia o muy difícil) | 0 | 2 (Todos los demás ganan 2) | 2 |
| **Aciertan ALGUNOS** (Escenario ideal) | 3 | 3 | 0 |

**Bonificaciones extra:**
Además de los puntos base, cualquier jugador (excepto el cuentacuentos) recibe **+1 punto extra por cada voto que haya recibido su carta falsa**, premiando su capacidad de engaño.

---

## 🔌 Gestión de Conexiones y Estado de Jugadores

El `DixitEngine` está diseñado para ser resiliente ante problemas de red o abandonos temporales. Para no bloquear la experiencia del resto, el motor maneja un registro de `disconnectedPlayers` y adapta dinámicamente las reglas.

* **Desconexión (`DISCONNECT_PLAYER`)**: Cuando un jugador pierde la conexión, el sistema lo registra. Inmediatamente, el motor reevalúa el estado de la mesa (`checkPhaseAdvancement`). Si el jugador desconectado era, por ejemplo, el único que faltaba por enviar su carta o emitir su voto, el motor ignora su ausencia y avanza automáticamente a la siguiente fase para que la partida no se congele.
* **Reconexión (`RECONNECT_PLAYER`)**: Un jugador puede volver a unirse en cualquier momento. El motor lo elimina de la lista de desconectados y vuelve a exigir su participación para avanzar de fase.
* **Bloqueo de Acciones Activas (`validatePlayerActive`)**: El motor lanza un error si se recibe una acción (como votar o jugar carta) de un jugador que consta como desconectado, evitando posibles desincronizaciones o acciones "zombi" desde clientes obsoletos.
* **Rotación del Cuentacuentos**: Durante la transición `NEXT_ROUND`, si el turno de ser el nuevo cuentacuentos recae sobre un jugador desconectado, el motor lo saltará automáticamente, iterando hasta encontrar al próximo jugador activo disponible.

## 🃏 Gestión del Mazo y Pila de Descartes

Para garantizar que la partida pueda continuar hasta alcanzar la condición de victoria por puntos, el motor recicla las cartas jugadas de forma autónoma.

* **Pila de Descartes (`discardPile`)**: Al finalizar cada ronda (en la transición de `SCORING` a `STORYTELLING`), todas las cartas que estaban en la mesa (`playedCards`) se retiran y se envían a la pila de descartes.
* **Rebarajado (Reshuffle)**: Cuando el motor intenta repartir nuevas cartas a los jugadores activos al final de la ronda y detecta que el `centralDeck` no tiene suficientes cartas, ejecuta una fusión. Toma todas las cartas de la `discardPile`, aplica un algoritmo de barajado aleatorio (Fisher-Yates) y las convierte en el nuevo `centralDeck`.
* **Agotamiento Total**: Solo en el caso extremo de que ni el mazo central ni la pila de descartes sumen cartas suficientes para reponer las manos de los jugadores activos, el motor abortará la partida, pasando el estado a `FINISHED` y calculando los ganadores con los puntos actuales.

## 🤝 Resolución de Empates (`determineWinners`)

Al alcanzar la fase `FINISHED`, el motor no se limita a buscar un único ganador. La lógica evalúa el registro global de `scores` y busca la puntuación máxima. Si dos o más jugadores comparten exactamente la misma cantidad de puntos (ya sea cruzando la barrera de los 30 puntos a la vez o tras un agotamiento del mazo), el array `winners` en el estado global incluirá los IDs de todos los jugadores empatados, permitiendo al frontend mostrar una pantalla de "Empate" o "Victoria Compartida" según lo requiera el diseño de la interfaz.
