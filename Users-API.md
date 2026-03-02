# 👤 Usuarios (Users)
*Requieren Autenticación (Bearer Token)*

Gestiona el perfil, inventario, cartas y mazos del usuario autenticado.

### `GET /users/profile`
Obtiene los detalles del perfil del usuario autenticado.

### `GET /users/balance`
Obtiene la economía actual del usuario (monedas y gemas).

### `GET /users/inventory`
Obtiene el inventario de comodines y objetos no equipables del usuario.

### `GET /users/search?q={query}`
Busca otros usuarios por nombre.
* **Query Params:** \`q\` (Obligatorio) - Texto de búsqueda.

### `GET /users/cards`
Obtiene la colección de cartas completas que posee el usuario.

---

## 🃏 Gestión de Mazos (Decks)

### `GET /users/decks`
Obtiene la lista de mazos creados por el usuario.

### `POST /users/decks`
Crea un nuevo mazo. La API valida que el usuario posea todas las cartas en su colección.
* **Body:**
    \`\`\`json
    {
      "name": "Mazo Velocidad",
      "cardIds": ["col_base_c_001", "col_base_c_002"]
    }
    \`\`\`

### `PUT /users/decks/:deckId`
Actualiza un mazo existente. Requiere que el mazo pertenezca al usuario.
* **Parámetros:** \`deckId\` (Prefijo: \`d_\`)

### `DELETE /users/decks/:deckId`
Elimina un mazo existente. Requiere ser el propietario.