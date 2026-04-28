# 🎲 1. Casillas Especiales del Tablero

Durante la fase de resolución de puntuaciones, el servidor escanea las posiciones (puntuaciones) de todos los jugadores. Si un jugador aterriza en una casilla configurada en **BOARD_CONFIG**, se dispara un efecto inmediato.

---

## 🔢 Casillas Impares (ODD) y Pares (EVEN)
Estas casillas premian o castigan a los jugadores dependiendo de su **orden de llegada** durante la partida. El servidor guarda un registro temporal en Redis (**boardRegistry**) para saber quién pisó la casilla primero.

* **Casillas Impares:** El 1º en llegar gana +1 punto, el 2º pierde -1 punto, el 3º gana +2, el 4º pierde -2, etc.
* **Casillas Pares:** Funciona a la inversa. El 1º pierde -1 punto, el 2º gana +1, el 3º pierde -2, el 4º gana +2.

---

## 🃏 Casilla Shuffle (Intercambio)
El efecto de esta casilla varía drásticamente según el modo de juego activo:

* **Modo STANDARD:** El jugador descarta toda su mano actual en la pila de descartes y roba el mismo número de cartas del mazo central. Si el mazo se agota, el servidor rebaraja automáticamente la pila de descartes (**discardPile**) para formar un mazo nuevo.
* **Modo STELLA:** ¡Caos total! En lugar de cambiar cartas, el jugador **intercambia su puntuación actual** con otro jugador elegido al azar.

---

## 🌌 Casilla Bonus Random: Vórtice de Modo
Esta casilla introduce una mecánica de inestabilidad dimensional. Al caer en ella, existe una **probabilidad del 65%** (configurable vía `CHANGE_OFFER_PROBABILITY`) de que el servidor ofrezca al jugador alterar las reglas de la partida.

* **Mecánica Bidireccional:** * Si la partida está en modo **STANDARD**, se ofrece cambiar a **STELLA**.
    * Si la partida está en modo **STELLA**, se ofrece volver a **STANDARD**.
* **Evento:** El jugador recibe `server:game:mode_change_offer`.
* **Acción de respuesta:** Para aceptar, el cliente debe enviar la acción `ACCEPT_MODE_CHANGE`.
* **Impacto:** Al aceptar, se notifica a toda la sala mediante un evento especial y se actualiza el `mode` en el estado global, cambiando el motor de lógica (Engines) para la siguiente ronda.

---

## ⚖️ Casilla de Equilibrio (CHECKPOINT_65)
Actúa como un mecanismo de alcance (Catch-up). Al caer en este punto de control, los jugadores ganan puntos adicionales basados en su **puesto actual en el ranking global**. 

El 1º puesto (el que va ganando) gana +1 punto, el 2º gana +2 puntos, el 3º gana +3 puntos, etc., ayudando a los rezagados a recortar distancias rápidamente.