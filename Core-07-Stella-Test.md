# Testing: Simulación de Motor (Stella: Dixit Universe)

La arquitectura compartida nos permite usar la misma filosofía de testing para el modo Stella. A diferencia de Dixit Clásico, donde la ronda termina cuando todos votan, Stella requiere evaluar un carrusel de turnos dinámico y condiciones de victoria parciales ("Chispas"). 

Hemos implementado un **test de integración** para validar el comportamiento del `StellaStrategy` en su escenario más exigente.

## 🎯 Objetivo del Test de Stella

El test `Flujo completo de ronda con Chispas, Caídas y avance de turnos dinámico` verifica la correcta asignación de puntos por coincidencias múltiples o únicas, el castigo por revelar cartas en solitario y la finalización automática de la fase cuando la mesa se queda sin movimientos válidos.

## 🧪 Escenario de Prueba (Flujo de la Ronda)

Partimos de un estado inicial adaptado para Stella: un mazo central, una mesa compartida con 15 cartas numeradas (del 1 al 15) y una palabra clave activa (`"Universo"`).

### 1. Marcado Secreto (`STELLA_MARKING` ➔ `STELLA_REVEAL`)
Simulamos el envío de identificadores de cartas por parte de los jugadores:
* `P1` marca `[1, 2]`
* `P2` marca `[1, 3]`
* `P3` marca `[2]`
* `P4` marca `[1]`
* **Validación:** Al recibir las marcas del último jugador (`P4`), el motor cambia la fase a `STELLA_REVEAL` y asigna el primer turno de exploración al primer jugador activo (`P1`).

### 2. Revelación y Chispas (`STELLA_REVEAL` ➔ `SCORING`)
Se simula el turno secuencial forzando tres escenarios distintos:

* **Turno 1 (`P1` revela `1`):** La carta `1` fue marcada también por `P2` y `P4`. Al haber múltiples coincidencias, es una *Chispa Normal*. El motor otorga 2 puntos a P1, P2 y P4. El turno salta a `P2`.
* **Turno 2 (`P2` revela `3`):** Nadie más marcó la carta `3`. Es una *Caída*. El motor no otorga puntos, añade a `P2` al array `fallenPlayers` y le retira el derecho a seguir jugando. El turno salta a `P3`.
* **Turno 3 (`P3` revela `2`):** La carta `2` solo fue marcada por `P1`. Al ser una coincidencia exclusiva entre dos jugadores, es una *Súper Chispa*. El motor otorga 3 puntos a `P1` (alcanzando 5 en total) y 3 puntos a `P3`.
* **Validación del Fin de Ronda:** Al terminar el turno 3, el motor evalúa la mesa. `P1`, `P3` y `P4` ya han revelado todas las cartas de sus listas. `P2` está caído y bloqueado. Al no haber movimientos posibles, el motor salta todas las validaciones de turno y cambia la fase directamente a `SCORING`.

### 3. Limpieza y Siguiente Ronda (`SCORING` ➔ `STELLA_MARKING`)
* Se envía la acción global `NEXT_ROUND`.
* **Validación de Mantenimiento:**
    * Las 15 cartas de la mesa anterior se retiran a la pila de descartes (`discardPile`).
    * El motor extrae 15 cartas nuevas del `centralDeck` y las coloca en la mesa.
    * Las matrices de `playerMarks`, `revealedCards` y `fallenPlayers` se vacían por completo, dejando el estado prístino para comenzar el marcado de la siguiente palabra.
