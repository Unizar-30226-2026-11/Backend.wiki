# 🤝 Amigos (Friends)
*Requieren Autenticación (Bearer Token)*

### `GET /friends`
Obtiene la lista de amigos confirmados.

### `GET /friends/requests`
Obtiene las solicitudes de amistad pendientes recibidas.

### `POST /friends/requests`
Envía una solicitud de amistad a otro usuario.
* **Body:**
    \`\`\`json
    {
      "targetUserId": "u_xyz789"
    }
    \`\`\`
* **Respuestas:** \`201 Created\` (éxito) o \`400 Bad Request\` (si ya son amigos o existe solicitud pendiente).

### `PUT /friends/requests/:requestId`
Responde a una solicitud de amistad entrante.
* **Body:**
    \`\`\`json
    {
      "action": "accept" // o "reject"
    }
    \`\`\`

### `DELETE /friends/:friendId`
Elimina un usuario de la lista de amigos confirmados.