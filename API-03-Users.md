# 👤 Gestión de Usuarios y Cuenta (API)

Este módulo es el núcleo de la experiencia del jugador. Centraliza la identidad, el progreso económico y la gestión de activos (cartas y mazos), garantizando que cada interacción esté protegida por capas de validación de propiedad.

> 🔒 **Seguridad de Nivel de Ruta:** Todas las operaciones dentro de este módulo requieren un **Bearer Token** válido. El `userId` no se envía en el cuerpo de las peticiones de lectura/borrado de cuenta; se extrae directamente del token decodificado para prevenir ataques de suplantación (*ID Spoofing*).

---

## 📂 Endpoints de Perfil y Cuenta

Se han integrado capacidades de gestión de identidad para permitir que el usuario mantenga su perfil actualizado o ejerza su derecho al borrado de datos.

| Método | Endpoint | Recurso | Descripción |
| :--- | :--- | :--- | :--- |
| **GET** | `/profile` | Perfil | Recupera datos públicos y privados (email, stats, fecha de registro). |
| **PUT** | `/profile` | Perfil | Actualiza el `username`. Requiere validación de formato y disponibilidad. |
| **PATCH** | `/status` | Presencia | Cambia el estado de visibilidad del jugador (Online, Invisible, etc.). |
| **DELETE** | `/` | Cuenta | **Borrado total.** Elimina al usuario y realiza una limpieza en cascada de sus mazos. |
| **GET** | `/balance` | Economía | Consulta en tiempo real de divisas (**Coins** y **Gems**). |
| **GET** | `/cards` | Colección | Lista detallada de cartas poseídas y su cantidad por ID. |

### 🔍 Motor de Búsqueda
* **GET** `/search?q={query}`: Permite localizar otros jugadores. Es un endpoint optimizado para búsquedas parciales. Si el parámetro `q` está ausente, el sistema interrumpe la petición con un error **400**.

---

### 🟢 Estados de Presencia
El sistema gestiona la visibilidad social del jugador mediante cuatro estados estándar:
* **ONLINE:** Estado por defecto al conectar. El usuario es totalmente visible para sus amigos.
* **AWAY / BUSY:** Estados informativos para indicar que el usuario no está disponible para interactuar.
* **INVISIBLE:** El usuario aparece como **Desconectado** en las listas de sus amigos. Permite jugar de forma privada sin notificar entradas en sesión o cambios de actividad.

---

## 🃏 Ciclo de Vida de los Mazos (Decks)

La gestión de mazos utiliza una lógica de validación circular para asegurar que ningún jugador entre en partida con cartas que no posee.

* **POST `/decks`**: Crea una nueva estrategia. El sistema verifica que el nombre sea único para el usuario.
* **PUT `/decks/:deckId`**: Permite la edición completa de un mazo existente.
* **DELETE `/decks/:deckId`**: Eliminación lógica y física del recurso.

---

## 🛡️ Capas de Validación y Lógica de Negocio

Para mantener la integridad de la base de datos, cada petición atraviesa un pipeline de middlewares especializados:

1.  **Integridad de Formato (`validateUsernameBody`, `validateDeckBody`):** Actúa como primera barrera. Verifica que los strings no sean inyecciones de código, que cumplan con la longitud mínima y que los arrays de IDs sean válidos.
2.  **Validación de Identidad (`isDeckOwner`):** En operaciones de modificación (`PUT`, `DELETE`), este middleware confirma que el `deckId` solicitado pertenece realmente al `userId` del token. Si no hay coincidencia, se devuelve un **403 Forbidden**.
3.  **Consistencia de Inventario (`hasCardsInCollection`):** Antes de guardar un mazo, el sistema cruza los `cardIds` enviados con el inventario real del usuario. Esta validación es crítica para evitar el "hackeo" de mazos con cartas legendarias no obtenidas.
4. **Validación de Identidad y Presencia:** >    * `validateUsernameBody`: Filtra caracteres no permitidos y asegura que el nombre tenga entre 3 y 20 caracteres antes de procesar el cambio en el perfil.
    * `validateStatusBody`: Restringe los cambios de estado exclusivamente a los valores permitidos (`ONLINE`, `AWAY`, `BUSY`, `INVISIBLE`), bloqueando cualquier otro valor.

---

## 🛑 Diccionario de Errores

| Código | Estado | Causa Probable |
| :--- | :--- | :--- |
| **400** | Bad Request | El `username` no cumple el formato o el nombre de mazo está vacío. |
| **401** | Unauthorized | Token expirado, inválido o inexistente. |
| **403** | Forbidden | Intento de editar un mazo ajeno o incluir cartas no poseídas. |
| **404** | Not Found | El `deckId` o el perfil solicitado no existen en los registros actuales. |
| **500** | Server Error | Fallo inesperado en la persistencia de datos o pérdida de conexión con la DB. |
