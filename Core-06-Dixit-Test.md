# Testing: Simulación de Motor (Dixit Clásico)

Para garantizar la estabilidad del `DixitEngine` y de la estrategia `StandardStrategy`, hemos implementado un conjunto de **tests de integración** utilizando Jest. En lugar de probar funciones aisladas, simulamos el flujo completo de una ronda, de principio a fin, imitando el comportamiento real de los jugadores.

## 🎯 Objetivo del Test Principal

El test `Flujo completo de ronda con puntuación parcial y bonos por engaño` valida que la máquina de estados transicione correctamente a través de todas sus fases y que el motor matemático de puntuación aplique las reglas oficiales de Dixit.

## 🧪 Escenario de Prueba (Flujo de la Ronda)

Partimos de un estado inicial manipulado con 4 jugadores (`P1`, `P2`, `P3`, `P4`), donde `P1` es forzado como Narrador para tener un entorno controlado y predecible.

### 1. Narración (`STORYTELLING` ➔ `SUBMISSION`)
* `P1` envía la carta `10` con la pista *"Un viaje espacial"*.
* **Validación:** El motor debe registrar la pista y cambiar la fase a `SUBMISSION`.

### 2. Envío de Cartas (`SUBMISSION` ➔ `VOTING`)
* `P2`, `P3` y `P4` envían cartas falsas de sus manos (`20`, `30`, `40`).
* **Validación:** Al recibir la última carta, el motor agrupa las 4 cartas, las mueve a la mesa (`boardCards`) y cambia la fase a `VOTING`. Se verifica que el array contiene exactamente esas 4 cartas, sin importar el orden (ya que el motor las baraja).

### 3. Votación y Puntuación (`VOTING` ➔ `SCORING`)
Se simula el siguiente cruce de votos:
* `P2` acierta (vota la carta original `10`).
* `P3` es engañado (vota la carta `20`, perteneciente a `P2`).
* `P4` acierta (vota la carta original `10`).
* **Validación Matemática:**
    * **P1 (Narrador):** Recibe 3 puntos (acierto parcial).
    * **P2:** Recibe 4 puntos (3 por acertar + 1 de bono porque P3 votó su carta).
    * **P3:** Recibe 0 puntos (falló y nadie votó su carta).
    * **P4:** Recibe 3 puntos (acertó, pero nadie votó su carta).

### 4. Limpieza y Siguiente Ronda (`SCORING` ➔ `STORYTELLING`)
* Se envía la acción de sistema `NEXT_ROUND`.
* **Validación de Mantenimiento:**
    * Las 4 cartas jugadas deben estar ahora en la pila de descartes (`discardPile`).
    * Todos los jugadores deben haber robado una carta nueva (sus manos vuelven a tener 6 cartas).
    * El rol de Narrador (`storytellerId`) debe haber rotado al siguiente jugador (`P2`).
    * La fase vuelve a empezar en `STORYTELLING`.

## 🛠️ Buenas Prácticas Aplicadas

* **Inmutabilidad Comprobada:** Como cada paso se asigna a la variable `state` reescribiéndola (`state = DixitEngine.transition(...)`), aseguramos indirectamente que el motor devuelve una copia nueva del estado y no muta referencias anteriores.
* **Agnosticismo de Orden:** Usamos `expect.arrayContaining` de Jest para validar los arrays de la mesa y descartes, asegurando que el test no sea frágil ante los barajados aleatorios del motor.
