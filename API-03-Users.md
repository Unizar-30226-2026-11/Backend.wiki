# 👤 Usuarios y Gestión de Recursos (Users)

Este módulo centraliza la gestión del perfil, la economía y las pertenencias del jugador. Todos los recursos aquí gestionados están vinculados estrictamente a la identidad del usuario autenticado.

> 🔒 **Seguridad:** Todas las rutas requieren **Autenticación (Bearer Token)**. El sistema utiliza el `id` extraído del token para asegurar que un usuario solo acceda a sus propios datos.

---

## 📂 Perfil e Inventario

El sistema organiza los recursos del usuario en tres categorías lógicas para optimizar la consulta y el rendimiento:

| Endpoint | Recurso | Descripción |
| --- | --- | --- |
| `GET /api/users/profile` | **Perfil** | Datos básicos del usuario (username, email, stats). |
| `GET /api/users/balance` | **Economía** | Saldo actual de **Coins** y **Gems**. |
| `GET /api/users/inventory` | **Objetos** | Comodines y consumibles que no son cartas. |
| `GET /api/users/cards` | **Colección** | Todas las cartas individuales que el usuario posee. |

### 🔍 Búsqueda de Usuarios

* **Endpoint:** `GET /api/users/search?q={query}`
* **Requisito:** Es obligatorio enviar el parámetro `q`. De lo contrario, la API devolverá un error `400 Bad Request`.

---

## 🃏 Gestión de Mazos (Decks)

La creación y modificación de mazos es una de las áreas más críticas del sistema, ya que garantiza la integridad competitiva del juego.

### Endpoints de Mazos

* **`GET /users/decks`**: Lista todos los mazos del usuario.
* **`POST /users/decks`**: Crea un mazo nuevo.
* *Body:* `{ "name": "string", "cardIds": ["id1", "id2"] }`


* **`PUT /users/decks/:deckId`**: Modifica un mazo existente. Requiere prefijo `d_` en el ID.
* **`DELETE /users/decks/:deckId`**: Elimina un mazo de forma permanente.

---

## 🛡️ Reglas de Validación y Seguridad

Para que un mazo sea válido, el sistema aplica una cadena de verificaciones antes de persistir los datos en la base de datos:

1. **Validación de Formato (`validateDeckBody`):** Se asegura de que el mazo tenga un nombre y que la lista de `cardIds` no esté vacía.
2. **Verificación de Posesión (`hasCardsInCollection`):** El sistema contrasta los IDs enviados contra la colección real del usuario. Si el jugador intenta usar una carta que no tiene, recibe un **403 Forbidden**.
3. **Propiedad del Recurso (`isDeckOwner`):** En operaciones `PUT` y `DELETE`, un middleware verifica que el `deckId` pertenezca al usuario que realiza la petición, evitando que se borren o editen mazos ajenos.

> **⚡ Optimización Técnica:** Para validar colecciones grandes, el sistema utiliza estructuras de datos tipo **Set** (complejidad O(1)), comparando instantáneamente las cartas solicitadas contra las poseídas para mantener la latencia al mínimo.

---

## 🛑 Respuestas de Error Comunes

* **400 Bad Request:** Falta el parámetro de búsqueda `q` o el cuerpo del mazo está mal formado.
* **403 Forbidden:** Intento de usar cartas no poseídas en la colección.
* **404 Not Found:** El perfil buscado o el `deckId` especificado no existen.
* **500 Internal Server Error:** Error genérico al procesar la base de datos o el inventario.
