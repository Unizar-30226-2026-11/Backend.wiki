# ¿Cómo se juega a Stella: Dixit Universe?

Stella es un juego competitivo de la misma familia que Dixit, pero en lugar de contar historias, se basa en la **asociación de ideas compartida**. 

## Reglas Básicas
En lugar de que cada jugador tenga una mano de cartas, todos miran **el mismo tablero de 15 cartas**.
1. **La Palabra:** Al inicio de la ronda se revela una palabra clave (ej. "Bosque").
2. **Fase de Marcado (Secreta):** Cada jugador observa las 15 cartas y anota en secreto cuáles asocia con la palabra. Deben elegir entre 1 y 10 cartas. El riesgo está en la "Oscuridad": si eres el jugador que más cartas marca, corres el riesgo de perder puntos si fallas.
3. **Fase de Revelación (Pública):** Por turnos, un jugador señala una de las cartas que marcó.
    * **Chispa (Acierto):** Si al menos otro jugador también marcó esa carta, todos los que la marcaron ganan puntos.
    * **Caída (Fallo):** Si **nadie más** marcó esa carta, el jugador "se cae". Se queda fuera el resto de la ronda y no puede revelar ni puntuar más cartas.
4. **Fin de Ronda:** La ronda termina cuando todos se han caído o todos han revelado sus cartas con éxito. Gana quien acumule más puntos al final de la partida.

También se puede ver un vídeo tutorial en este vídeo: [STELLA DIXIT UNIVERSE 💭 Cómo se juega](https://youtu.be/ZfvCFG3HHDY).

---

# Estrategia: Stella (`StellaStrategy`)

La clase `StellaStrategy` gestiona las mecánicas de asociación de palabras y el tablero compartido del modo *Stella: Dixit Universe*. A diferencia del Dixit clásico, aquí no hay mazo personal; toda la interacción ocurre sobre un tapete común de 15 cartas.

## 🔄 Flujo de Fases (Máquina de Estados)

### 1. Marcado Secreto (`STELLA_MARKING`)
* **Actores:** Todos los jugadores activos simultáneamente.
* **Acción esperada:** `STELLA_SUBMIT_MARKS`.
* **Reglas de validación:** Un jugador debe enviar un array de entre 1 y 10 identificadores de cartas. Todas las cartas enviadas deben existir obligatoriamente en el array `boardCards` actual.
* **Lógica:** El motor almacena las selecciones en secreto dentro del diccionario `playerMarks`. Cuando todos han enviado sus marcas, la fase avanza a la revelación y se designa al primer explorador (`currentScoutId`).

### 2. Revelación por Turnos (`STELLA_REVEAL`)
* **Actores:** Un jugador por turno (`currentScoutId`).
* **Acción esperada:** `STELLA_REVEAL_MARK`.
* **Reglas de validación:** El jugador solo puede revelar cartas que él mismo haya marcado en la fase anterior y que no hayan sido reveladas previamente. No puede actuar si está en la lista de caídos (`fallenPlayers`).
* **Lógica de Resolución:**
  * Se comprueba el cruce de datos: ¿Qué otros jugadores activos tienen esa carta en su lista de `playerMarks`?
  * **Caída:** Si la lista de coincidencias es cero, el jugador es añadido a `fallenPlayers` y pierde su turno para el resto de la ronda.
  * **Chispa:** Si hay coincidencias, se otorgan los puntos correspondientes a todos los jugadores involucrados. (Nota de implementación: se asignan 3 puntos por coincidencia única y 2 puntos por coincidencia múltiple).
  * Tras resolver la carta, el método `passScoutTurn` evalúa a quién le toca el siguiente turno válido.

## 🔀 Gestión de Turnos Dinámica (`passScoutTurn`)

A diferencia del Dixit clásico donde todos votan a la vez, Stella requiere un carrusel de turnos que muta constantemente. El método busca al siguiente jugador en el índice que cumpla dos condiciones estrictas:
1. No estar en la lista `fallenPlayers`.
2. Tener al menos una carta en sus `playerMarks` que no esté en `revealedCards`.

Si no encuentra a nadie válido, asigna `null` al rol, y el evaluador de fases finaliza la ronda.

## ♻️ Preparación de Turno (`handleNextRound`)

Al iniciar una nueva ronda o cambiar a este modo mediante *hot-swap*, la estrategia prepara el entorno específico de Stella:

1. **Limpieza y Descartes:** Mueve todas las cartas de la mesa anterior a la pila de descartes.
2. **Generación del Tablero:** Roba **exactamente 15 cartas** del mazo central (`centralDeck`) y las coloca en la mesa (`boardCards`). Si no hay suficientes, ejecuta un re-barajado usando los descartes.
3. **Asignación de Palabra:** Establece la palabra clave para la ronda.
4. **Reinicio de Contadores:** Limpia las marcas de los jugadores, las cartas reveladas y vacía la lista de jugadores caídos.
