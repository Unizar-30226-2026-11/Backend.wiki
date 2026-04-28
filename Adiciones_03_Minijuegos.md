# ⚔️ 2. Sistema de Conflictos y Minijuegos

Para evitar que dos fichas compartan la misma casilla en el tablero visual y añadir un componente competitivo, el juego implementa un sistema de resolución de conflictos mediante minijuegos 1vs1 (duración máxima: 15s). 

> [!IMPORTANT]
> **Modelo Autoritativo:** El resultado del minijuego ya no lo decide el cliente. El servidor actúa como **árbitro ciego**: recibe las puntuaciones de ambos jugadores por separado, las compara internamente y dicta el ganador. Esto garantiza la integridad del juego y evita manipulaciones.

---

## 🤜 Desempates Automáticos
Si la jugada normal hace que un jugador aterrice en la puntuación exacta de otro (excluyendo la casilla 0 de inicio), la partida se bloquea temporalmente activando el estado **isMinigameActive = true**.

* **Resolución:** El ganador del minijuego recibe **+1 punto**, deshaciendo el empate y avanzando una casilla. El perdedor se queda donde estaba (+0).

---

## 🤺 Casilla de Duelo (BET_DUEL)
Si un jugador cae en una casilla de duelo explícita en el tablero, puede desafiar a otro jugador a su elección. 

* **Resolución de alto riesgo:** Es un juego de suma cero. El ganador recibe **+2 puntos** directos, y el perdedor sufre **-2 puntos** (con un suelo mínimo de 0 puntos para evitar puntuaciones negativas).

---

## ⚖️ Lógica del Árbitro (Arbitration Flow)
El servidor gestiona el conflicto de forma asíncrona siguiendo estos pasos:

1. El servidor captura las puntuaciones individuales mediante la acción `SUBMIT_MINIGAME_SCORE`.
2. Los resultados se almacenan en el estado temporal del conflicto (`activeConflict.scores`).
3. Una vez recibidos ambos reportes, se comparan los valores:
    * **P1 > P2:** Gana el Jugador 1.
    * **P2 > P1:** Gana el Jugador 2.
    * **Empate:** El servidor realiza un **desempate aleatorio (Coin Flip)** interno para determinar el vencedor.

---

## 🛡️ Sistema Anti-Bloqueos (BullMQ)
**Problema:** ¿Qué pasa si un jugador cierra la aplicación o pierde la conexión durante un minijuego, dejando al rival esperando eternamente?

**Solución:** Al iniciar un conflicto, el servidor programa un trabajador en segundo plano utilizando BullMQ (**gameTimeoutsQueue**) con un margen de seguridad de 20 segundos. 
Si el frontend no reporta un ganador a tiempo (por fallo de red o desconexión), el servidor cancela el duelo forzosamente o le otorga la victoria automática al jugador que sigue conectado. Esto garantiza que la partida se desbloquee siempre y pueda continuar de forma fluida.

---

## 📡 Acciones de Socket Relacionadas
| Acción (`client:game:action`) | Payload | Descripción |
| :--- | :--- | :--- |
| `RESOLVE_DUEL` | `{ "targetId": "USER_ID" }` | Inicia el duelo contra el rival elegido. |
| `SUBMIT_MINIGAME_SCORE` | `{ "score": 1250 }` | Envía la puntuación obtenida al finalizar el minijuego. |