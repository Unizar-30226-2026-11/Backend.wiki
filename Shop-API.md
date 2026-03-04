# 🛒 Tienda y Economía (Shop)

Esta sección describe el funcionamiento del sistema económico, la adquisición de artículos y los mecanismos de seguridad implementados para garantizar la integridad de las transacciones.

> **Nota:** Todos los endpoints de la tienda requieren **Autenticación (Bearer Token)**.

---

## 💰 Sistema de Divisas

El ecosistema del juego se sustenta en una economía de doble divisa, reflejada en el perfil de cada usuario:

* **Coins (Monedas):** Divisa estándar obtenida mediante partidas y recompensas de juego.
* **Gems (Gemas):** Divisa premium para artículos exclusivos o aceleradores.

*Puedes consultar tu balance actual en el endpoint:* `GET /api/users/balance`

---

## 📑 Catálogo de la Tienda

La tienda ofrece diversos artículos que impactan en la jugabilidad o personalización:

* **Comodines (Wildcards):** Permiten modificar aspectos de la partida en tiempo real.
* **Mazos Temáticos:** Colecciones predefinidas de cartas (ej. Vampiros, Cyberpunk).
* **Cosméticos:** Elementos visuales para el perfil, avatares o el tablero.

### `GET /api/shop/items`

Obtiene la lista completa de artículos disponibles, su precio y tipo de divisa requerida.

---

## 🛍️ Proceso de Compra

### `POST /api/shop/buy`

Procesa la adquisición de un artículo y actualiza el inventario del jugador.

* **Cuerpo de la petición (JSON):**
```json
{
  "itemId": "deck_vampire"
}

```



### Flujo de Validación y Seguridad

Para evitar fraudes o errores de duplicidad, el sistema sigue esta cadena de responsabilidades:

1. **Validación de Formato (`validateBuyItemBody`):** Comprueba que el `itemId` sea válido.
2. **Verificación de Posesión (`checkItemNotOwned`):** Si el artículo no es consumible (como un mazo), se verifica que el usuario no lo tenga ya.
3. **Control de Concurrencia (`LockManager`):** Se intenta adquirir un "bloqueo" temporal para el usuario. Esto evita ataques de **Race Condition** (intentar comprar dos objetos simultáneamente con el mismo saldo).
4. **Procesamiento Atómico (`ShopService`):** Se valida el saldo, se resta el importe y se añade el objeto al inventario en una única operación segura.

---

## 🛡️ Gestión de Concurrencia y Errores

El sistema de la tienda utiliza respuestas HTTP específicas para comunicar reglas de negocio:

| Código | Estado | Motivo / Solución |
| --- | --- | --- |
| **200** | `OK` | Compra exitosa. Se devuelve el saldo actualizado y el item. |
| **400** | `Bad Request` | El usuario ya posee este artículo (no acumulable). |
| **402** | `Payment Required` | Fondos insuficientes (Coins o Gems). |
| **409** | `Conflict` | Hay una transacción en curso. El `LockManager` bloqueó la petición para evitar errores. |

### Garantía de Desbloqueo

El `LockManager` está implementado con bloques `finally`. Esto asegura que, independientemente de si la compra tiene éxito o falla por error del servidor, el usuario sea "desbloqueado" inmediatamente para seguir operando.

---

## 📦 Post-Compra: Inventario

Una vez completada la transacción, el artículo aparece inmediatamente en el inventario del usuario (`GET /api/users/inventory`).

* **Mazos/Cartas:** Se integran automáticamente en la colección global.
* **Cosméticos:** Quedan disponibles en el menú de personalización del perfil.
