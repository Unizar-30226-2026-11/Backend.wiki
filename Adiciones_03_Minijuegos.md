# ⚔️ 2. Sistema de Conflictos y Minijuegos

Para evitar que dos fichas compartan la misma casilla en el tablero visual, el juego implementa un sistema de resolución de empates mediante minijuegos 1 contra 1 (con una duración máxima de 15 segundos).

---

## 🤜 Desempates Automáticos
Si la jugada normal hace que un jugador aterrice en la puntuación exacta de otro (excluyendo la casilla 0 de inicio), la partida se bloquea temporalmente activando el estado **isMinigameActive = true**.

* **Resolución:** El ganador del minijuego recibe **+1 punto**, deshaciendo el empate y avanzando una casilla. El perdedor se queda donde estaba (+0).

---

## 🤺 Casilla de Duelo (BET_DUEL)
Si un jugador cae en una casilla de duelo explícita en el tablero, puede desafiar a otro jugador a su elección. 

* **Resolución de alto riesgo:** Es un juego de suma cero. El ganador recibe **+2 puntos** directos, y el perdedor sufre **-2 puntos** (con un suelo mínimo de 0 puntos para evitar puntuaciones negativas).

---

## 🛡️ Sistema Anti-Bloqueos (BullMQ)
**Problema:** ¿Qué pasa si un jugador cierra la aplicación o pierde la conexión durante un minijuego, dejando al rival esperando eternamente?

**Solución:** Al iniciar un conflicto, el servidor programa un trabajador en segundo plano utilizando BullMQ (**gameTimeoutsQueue**) con un margen de seguridad de 20 segundos. 
Si el frontend no reporta un ganador a tiempo (por fallo de red o desconexión), el servidor cancela el duelo forzosamente o le otorga la victoria automática al jugador que sigue conectado. Esto garantiza que la partida se desbloquee siempre y pueda continuar de forma fluida.