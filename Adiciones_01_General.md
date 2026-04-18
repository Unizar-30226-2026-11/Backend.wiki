# 🎮 Adiciones al Juego (Reglas y Mecánicas Extra)

Aunque las reglas base de los modos de juego están aisladas en el **Game Core** (DixitEngine y StellaEngine), nuestro servidor implementa una serie de mecánicas adicionales, eventos en tiempo real y sistemas económicos que enriquecen la experiencia y añaden dinamismo.

Toda esta lógica está centralizada y gestionada por los servicios principales del backend, concretamente **GameService** y **ShopService**.

---

## 🗂️ Índice de Mecánicas

Para explorar en detalle cómo funciona cada sistema a nivel matemático y de servidor, consulta las siguientes subpáginas:

* ➡️ **[1. Casillas Especiales del Tablero](Adiciones-02-Casillas):** Efectos de las casillas ODD, EVEN, Shuffle y Checkpoint de Equilibrio.
* ➡️ **[2. Conflictos y Minijuegos](Adiciones-03-Minijuegos):** Sistema de desempates, duelos y protección anti-bloqueos.
* ➡️ **[3. Evento: Estrella Fugaz](Adiciones-04-Estrella):** Generación asíncrona, trayectoria y recompensas del Power-up.
* ➡️ **[4. La Tienda Diaria (Economía)](Adiciones-05-Tienda):** Algoritmo de generación de ofertas personalizadas, temporizadores a medianoche y seguridad transaccional.