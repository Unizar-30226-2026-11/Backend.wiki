# 🤝 Sistema Social y de Amistad

El **Sistema Social** permite a los jugadores conectar entre sí, gestionar una lista de contactos confirmados y controlar sus interacciones mediante un flujo de solicitudes moderado y validado.

## 🔐 Autenticación

Todos los endpoints detallados a continuación requieren un **Bearer Token** válido en el encabezado de la petición:
`Authorization: Bearer <tu_token_aquí>`

---

## 🔄 Ciclo de Vida de una Solicitud

La interacción entre dos usuarios no es instantánea; sigue un flujo de estados para garantizar el consentimiento mutuo:

1. **En Envío:** Un usuario emite una solicitud mediante el ID del destinatario (`u_xyz`).
2. **Pendiente:** La solicitud reside en la bandeja de entrada del destinatario.
3. **Resolución:** El destinatario decide el resultado final:
* **Aceptar:** Crea una relación bidireccional (Amigos).
* **Rechazar:** Elimina la solicitud del sistema sin crear el vínculo.



---

## 🛠 Referencia de la API

### Gestión de Amigos Confirmados

| Método | Endpoint | Descripción |
| --- | --- | --- |
| **GET** | `/friends` | Obtiene la lista de amigos con estado "confirmado". |
| **DELETE** | `/friends/:friendId` | Elimina la relación de amistad de forma bidireccional. |

### Gestión de Solicitudes

#### `GET /friends/requests`

Obtiene las solicitudes de amistad pendientes que el usuario autenticado ha **recibido**.

#### `POST /friends/requests`

Envía una nueva solicitud de amistad.

* **Body:**
```json
{
  "targetUserId": "u_xyz789"
}

```


* **Respuestas:** * `201 Created`: Solicitud enviada con éxito.
* `400 Bad Request`: Si ya existe una relación o la solicitud es hacia uno mismo.



#### `PUT /friends/requests/:requestId`

Responde a una solicitud entrante.

* **Body:**
```json
{
  "action": "accept" // Opciones: "accept" | "reject"
}

```


* **Restricción:** Solo el `toUserId` original puede ejecutar esta acción.

---

## ⚖️ Reglas de Negocio y Validaciones

Para mantener la integridad de los datos y evitar el spam, el `FriendService` y los middlewares aplican las siguientes reglas:

### 🚫 Restricciones de Relación

* **Auto-solicitud:** No puedes ser tu propio amigo (aunque seas genial). El sistema valida que `senderId !== targetUserId`.
* **Duplicidad:** No se permite enviar una solicitud si ya existe una relación previa (ya sean amigos o haya una solicitud pendiente).

### 🔍 Formato de Identificadores (Prefixes)

El middleware `validateIdParam` asegura que los IDs sigan el estándar del proyecto:

* **Usuarios:** Deben comenzar con `u_` (ej. `u_abc123`).
* **Solicitudes:** Deben comenzar con `req_` (ej. `req_def456`).

### 🛡️ Seguridad y Autorización

* **403 Forbidden:** Si intentas aceptar o rechazar una solicitud que no fue dirigida a ti, el sistema denegará la acción.
* **Validación de Body:** El middleware `validateRespondRequestBody` solo permite los strings exactos `accept` o `reject`.

---

## 💡 Guía para Desarrolladores (Frontend)

Para implementar una experiencia de usuario fluida, sigue estas recomendaciones:

1. **Búsqueda Previa:** Antes de llamar a `POST /friends/requests`, utiliza el endpoint de búsqueda `/api/users/search` para validar que el usuario existe y obtener su `u_ID` correcto.
2. **Sincronización:** Al recibir un `200 OK` en un `DELETE /friends/:friendId`, asegúrate de eliminar al usuario de la lista local en el cliente, ya que la relación se rompe para ambos lados en la base de datos.
3. **Feedback de Errores:** Si la API devuelve un `400`, informa al usuario si la solicitud ya estaba pendiente para evitar clics repetidos innecesarios.
