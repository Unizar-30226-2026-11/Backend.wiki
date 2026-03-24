# Testing: Simulación de Motor (Stella: Dixit Universe)

La arquitectura compartida nos permite usar la misma filosofía de testing para el modo Stella. A diferencia del Dixit Clásico, donde la ronda termina cuando todos votan, Stella requiere evaluar un carrusel de turnos dinámico y condiciones de victoria parciales ("Chispas") que se calculan en diferido.

Hemos implementado un **test de integración** para validar el comportamiento del `StellaStrategy` en su escenario más exigente, forzando la mecánica de riesgo máxima.

## 🎯 Objetivo del Test de Stella

El test `Flujo completo de ronda con Chispas, Caídas, penalidad En la Oscuridad y avance dinámico` verifica la correcta asignación de puntos temporales, el castigo por revelar cartas en solitario siendo el jugador con más marcas, y el volcado matemático correcto al marcador global cuando la mesa se queda sin movimientos válidos.

## 🧪 Escenario de Prueba (Flujo de la Ronda)

Partimos de un estado inicial adaptado para Stella: un mazo central, una mesa compartida con 15 cartas numeradas (del 1 al 15) y una palabra clave activa (`"Universo"`). Se inicializan los nuevos marcadores de la ronda (`roundScores` y `successfulMarks`).

### 1. Marcado Secreto (`STELLA_MARKING` ➔ `STELLA_REVEAL`)
Simulamos el envío de identificadores de cartas por parte de los jugadores, forzando a uno de ellos a asumir el riesgo:

* `P1` marca `[1, 2, 4]` (3 cartas - Máximo).
* `P2` marca `[1, 3]` (2 cartas).
* `P3` marca `[2]` (1 carta).
* `P4` marca `[1]` (1 carta).

**Validación:** Al recibir las marcas de todos, el motor cambia la fase a `STELLA_REVEAL`. Como `P1` tiene estrictamente más marcas que el resto, el motor le asigna la propiedad `inTheDarkPlayerId`. El primer turno se otorga a `P1`.

### 2. Revelación y Puntuación Temporal (`STELLA_REVEAL`)
Se simula el turno secuencial forzando cuatro escenarios distintos para probar el marcador en diferido:

* **Turno 1 (`P1` revela `1`):** La carta `1` fue marcada también por `P2` y `P4`. Al haber múltiples coincidencias, es una *Chispa Normal*. El motor otorga 2 puntos temporales en `roundScores` a P1, P2 y P4. El contador `successfulMarks` de P1 sube a 1. El marcador global `scores` se mantiene intacto en 0. El turno salta a `P2`.
* **Turno 2 (`P2` revela `3`):** Nadie más marcó la carta `3`. Es una *Caída*. El motor añade a `P2` al array `fallenPlayers` y le retira el derecho a seguir jugando. El turno salta a `P3`.
* **Turno 3 (`P3` revela `2`):** La carta `2` solo fue marcada por `P1`. Al ser una coincidencia exclusiva, es una *Súper Chispa*. El motor otorga 3 puntos temporales a `P1` (alcanzando 5 en total) y 3 puntos a `P3`. El contador `successfulMarks` de P1 sube a 2. P4 ya tiene todas sus marcas reveladas, así que el motor se lo salta y devuelve el turno a `P1`.
* **Turno 4 (`P1` revela `4`):** Nadie más marcó esta carta. Es una *Caída*. `P1` es añadido a `fallenPlayers`.

### 3. Penalización y Volcado al Marcador (`SCORING`)
**Validación del Fin de Ronda:** Al terminar el turno 4, el motor detecta que P1 y P2 están caídos, y P3 y P4 no tienen más cartas por revelar. Se cierra la fase y se ejecuta la lógica de resolución:

* **Aplicación de Riesgo:** El motor detecta que `P1` era el jugador `inTheDarkPlayerId` y que se encuentra en `fallenPlayers`.
* **Cálculo:** Se le resta el valor de sus aciertos previos (`successfulMarks` = 2) de sus puntos temporales (`roundScores` = 5).
* **Volcado Final:** P1 transfiere exactamente 3 puntos (5 - 2) a su marcador global `scores`. El resto de jugadores transfieren sus puntos temporales con normalidad (P2 salva sus 2 puntos conseguidos antes de caer).

### 4. Limpieza y Siguiente Ronda (`SCORING` ➔ `STELLA_MARKING`)
Se envía la acción global `NEXT_ROUND`.

**Validación de Mantenimiento:**
* Las 15 cartas de la mesa anterior se retiran a la pila de descartes (`discardPile`).
* El motor extrae 15 cartas nuevas del `centralDeck` y las coloca en la mesa.
* Las matrices `playerMarks`, `revealedCards` y `fallenPlayers` se vacían.
* Se reinician a cero los diccionarios temporales `roundScores` y `successfulMarks`, y `inTheDarkPlayerId` vuelve a ser `null`.
