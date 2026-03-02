# 🛒 Tienda (Shop)
*Requieren Autenticación (Bearer Token)*

La tienda incorpora un **Lock Manager** (control de concurrencia) para evitar que se procesen dos compras simultáneas para el mismo usuario.

### `GET /shop/items`
Obtiene el catálogo de artículos disponibles en la tienda (mazos temáticos, cosméticos, comodines).

### `POST /shop/buy`
Procesa la compra de un artículo de la tienda.
* **Body:**
    \`\`\`json
    {
      "itemId": "deck_vampire"
    }
    \`\`\`
* **Respuestas Notables:**
    * \`200 OK\`: Compra exitosa, devuelve el saldo actualizado.
    * \`400 Bad Request\`: Ya posees este artículo.
    * \`402 Payment Required\`: Fondos insuficientes.
    * \`409 Conflict\`: Hay una transacción en curso. Por favor, espera.