# ⭐ 3. Evento: Estrella Fugaz (Power-up)

La Estrella Fugaz es un evento asíncrono y espontáneo que requiere reflejos rápidos por parte de los jugadores. A diferencia del flujo por turnos, este evento premia al más rápido de la sala.

---

## 🚀 Ciclo de Vida del Evento

1. **Aparición:** El servidor genera una trayectoria aleatoria (por ejemplo, desde el borde izquierdo hacia el derecho) y calcula un tiempo de vuelo variable de entre 2 y 4 segundos de duración.
2. **Recompensa:** El primer jugador en hacer clic sobre ella y enviar el evento (**claimStar**) al servidor recibe **+3 puntos** directos a su marcador personal.
3. **Expiración Controlada:** Si nadie hace clic antes de que el temporizador termine, un proceso de BullMQ limpia el estado de la estrella en Redis, desapareciendo de las pantallas sin otorgar puntos a nadie.

> **Nota de concurrencia:** El servidor valida internamente que solo el *primer* jugador que envíe la petición se lleve los puntos, descartando automáticamente los clics de los demás rivales que lleguen milisegundos más tarde.