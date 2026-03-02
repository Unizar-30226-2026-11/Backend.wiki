# 🎮 Salas de Juego (Lobbies)
*Requieren Autenticación (Bearer Token)*

Endpoints dedicados al *matchmaking* y creación de salas previas a la conexión por WebSocket.

### `GET /lobbies`
Obtiene la lista de salas públicas que están esperando jugadores.
* **Query params (Opcional):** \`?search=Novatos\` (Filtra las salas por nombre).

### `POST /lobbies`
Crea una nueva sala de juego. Genera automáticamente un código alfanumérico (\`lobbyCode\`).
* **Body:**
    \`\`\`json
    {
      "name": "Mi Super Partida",
      "maxPlayers": 4,         // Entre 3 y 6
      "engine": "Classic",     // "Classic" o "Stella"
      "isPrivate": false       // Booleano
    }
    \`\`\`

### `GET /lobbies/:lobbyCode`
Obtiene los detalles de una sala específica para permitir a los clientes conectarse.
* **Parámetros:** \`lobbyCode\` (Debe ser un código alfanumérico de 4 a 6 caracteres, ej: \`X7B9\`).
* **Reglas de negocio:** Si la sala ha alcanzado su límite (\`maxPlayers\`), devolverá un error \`403 Forbidden\` indicando que la sala está llena.