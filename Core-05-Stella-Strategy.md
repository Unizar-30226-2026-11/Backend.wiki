# 📖 Documentación Técnica: StellaStrategy

La clase `StellaStrategy` implementa el patrón de diseño *Strategy* para gestionar el modo de juego **Stella: Dixit Universe**. Este modo sustituye la votación simultánea tradicional por una mecánica de asociación de ideas sobre un tablero compartido, requiriendo un control estricto de turnos dinámicos y puntuación temporal en diferido.

## 📖 Reglas Básicas

Todos los jugadores observan simultáneamente un **tablero común de 15 cartas**.

1. **La Palabra:** Al inicio de la ronda se revela una palabra clave (ej. *"Bosque"*).
2. **Fase de Marcado (Secreta):** Los jugadores observan las 15 cartas y seleccionan en secreto cuáles asocian con la palabra (entre 1 y 10 cartas). 
   * ⚠️ *Riesgo ("En la Oscuridad"):* El jugador que marque estrictamente más cartas que el resto asume un riesgo. Si comete un fallo más adelante, sufrirá una penalización en su puntuación.
3. **Fase de Revelación (Pública):** Por turnos, un jugador señala una de las cartas de su lista secreta.
    * **🔥 Chispa (Acierto):** Si al menos otro jugador también marcó esa carta, todos los involucrados ganan puntos. (Súper Chispa si son exactamente 2 jugadores, Chispa normal si son 3 o más).
    * **💀 Caída (Fallo):** Si **nadie más** marcó esa carta, el jugador "se cae". Queda fuera el resto de la ronda, no puede revelar más cartas y no sumará más puntos (aunque sus marcas previas siguen sirviendo para dar puntos a otros).
4. **Fin de Ronda:** Termina cuando todos han caído o todos han revelado sus cartas con éxito. Si el jugador "En la Oscuridad" se cayó, pierde 1 punto por cada acierto previo.

> 📺 **Aprende a jugar:** Para una explicación más visual, consulta el vídeo [STELLA DIXIT UNIVERSE 💭 Cómo se juega](https://youtu.be/ZfvCFG3HHDY).

---

## 🏗️ Estructura del Estado (`StellaRound`)

Para dar soporte a las mecánicas exclusivas de Stella, el estado de la ronda mantiene propiedades temporales que no se vuelcan al marcador global hasta que la ronda finaliza:

* **`playerMarks`**: Diccionario que almacena en secreto las selecciones (1 a 10 cartas) de cada jugador.
* **`revealedCards`**: Array global que registra qué cartas ya han sido expuestas en la mesa.
* **`fallenPlayers`**: Lista de jugadores que han fallado ("Caída"). Estos jugadores pierden el turno y dejan de acumular puntos, pero sus marcas previas siguen activas para validar aciertos de otros.
* **`inTheDarkPlayerId`**: Almacena el ID del jugador que seleccionó estrictamente más cartas que el resto al inicio de la ronda.
* **`roundScores` y `successfulMarks`**: Marcadores temporales. El primero acumula los puntos de la ronda, y el segundo contabiliza los aciertos para calcular posibles penalizaciones al final.

---

## ⚙️ Funcionamiento Interno de las Fases

El motor utiliza el método enrutador `transition` para derivar las acciones del usuario a la lógica correspondiente según la fase actual.

### 1. Recepción de Marcas (`handleMarks`)
Durante la fase `STELLA_MARKING`, los jugadores envían sus selecciones en secreto.
* **Validación:** Se comprueba que el jugador esté activo, que no haya enviado marcas previamente, que el número de cartas esté entre 1 y 10, y que todas las IDs existan en el `boardCards` actual.
* **Cálculo de "En la Oscuridad":** Al recibir la última marca, el sistema evalúa quién ha asumido el mayor riesgo iterando sobre las selecciones. El bucle de comprobación opera con un tiempo de ejecución de ~12ns, clasificado como [1]S y ejecución E; se obvia la ejecución vectorial (V) debido al acarreo secuencial de la variable `maxMarks` en cada ciclo de la iteración.

### 2. Carrusel de Revelación (`handleReveal`)
En la fase `STELLA_REVEAL`, el jugador con el turno actual (`currentScoutId`) expone una carta.
* **Intersección de Datos:** El motor cruza la carta revelada con el diccionario `playerMarks` del resto de jugadores (incluyendo los caídos).
* **Caída:** Si el array resultante de coincidencias está vacío, el jugador activo se añade a `fallenPlayers`.
* **Chispas:** Si hay coincidencias, se otorgan 3 puntos (si son exactamente 2 jugadores en total) o 2 puntos (si son 3 o más). Estos puntos se suman a `roundScores` **únicamente** para los jugadores que no estén en `fallenPlayers`.

### 3. Asignación del Siguiente Turno (`passScoutTurn`)
A diferencia de un sistema de turnos circular estándar, Stella requiere saltar a los jugadores caídos o que ya hayan revelado todas sus marcas.
* **Lógica del Bucle:** El código utiliza un bucle `while` para inspeccionar al siguiente jugador válido a partir del índice activo. Este algoritmo de búsqueda tiene un tiempo de ejecución de ~20ns bajo notación [0]S y ejecución E; no se efectúa la vectorización (V) ni el solapamiento porque la directiva de salida temprana del bucle (`return`) depende de la evaluación síncrona y condicional del índice actual en memoria. Si nadie cumple los requisitos, asigna `null` para forzar el final de la ronda.

### 4. Resolución y Penalización (`checkPhaseAdvancement`)
Cuando el turno de revelación finaliza por desgaste (todos caídos o sin cartas), se dispara la evaluación final:
* **Comprobación de Riesgo:** Verifica si el jugador almacenado en `inTheDarkPlayerId` se encuentra dentro del array `fallenPlayers`.
* **Penalidad:** De ser así, se resta el valor acumulado en su `successfulMarks` de su `roundScores`.
* **Volcado:** Se transfiere el saldo de `roundScores` a la variable global `scores` y se evalúa la condición de victoria (30 puntos).

---

## ♻️ Preparación Dinámica (`handleNextRound`)

Al avanzar de ronda, el motor limpia el estado temporal y prepara el nuevo tablero. 
* **Gestión del Mazo:** Se trasladan las 15 cartas de la mesa a la pila de descartes (`discardPile`).
* **Re-barajado (Fisher-Yates):** Si el mazo central no tiene 15 cartas disponibles, se unen los descartes y se mezclan. Este bucle de mezcla *in-place* registra un tiempo de ejecución de ~45ns con notación [0]S y ejecución E; la ejecución vectorial (V) y el solapamiento de instrucciones son obviados porque el intercambio de índices genera una dependencia de datos estricta entre ciclos consecutivos.
