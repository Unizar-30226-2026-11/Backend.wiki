# 👤 Gestión de Usuarios y Cuenta (API)

Este módulo es el núcleo de la experiencia del jugador. Centraliza la identidad, el progreso económico, la gestión de activos (cartas y mazos) y la personalización estética, garantizando que cada interacción esté protegida por capas de validación de propiedad.

> 🔒 **Seguridad de Nivel de Ruta:** Todas las operaciones dentro de este módulo requieren un **Bearer Token** válido. El `userId` no se envía en el cuerpo de las peticiones de lectura/borrado de cuenta; se extrae directamente del token decodificado para prevenir ataques de suplantación (*ID Spoofing*).

---

## 📂 Endpoints de Perfil y Cuenta

Se han integrado capacidades de gestión de identidad y personalización para permitir que el usuario mantenga su perfil actualizado o gestione sus elementos cosméticos.

| Método | Endpoint | Recurso | Descripción |
| :--- | :--- | :--- | :--- |
| **GET** | `/profile` | Perfil | Recupera datos públicos y privados (email, stats, fecha de registro). |
| **PUT** | `/profile` | Perfil | Actualiza el `username`. Requiere validación de formato y disponibilidad. |
| **PATCH** | `/status` | Presencia | Cambia el estado de visibilidad del jugador (Online, Invisible, etc.). |
| **DELETE** | `/` | Cuenta | **Borrado total.** Elimina al usuario y realiza una limpieza en cascada de sus datos. |
| **GET** | `/balance` | Economía | Consulta en tiempo real de divisas (**Coins** y **Gems**). |
| **GET** | `/cards` | Colección | Lista detallada de cartas poseídas y su cantidad por ID. |
| **GET** | `/boards` | Cosméticos | Lista los tableros adquiridos por el usuario en la tienda. |
| **POST** | `/boards/active`| Cosméticos | Define qué tablero se mostrará visualmente durante las partidas. |

### 🔍 Motor de Búsqueda
* **GET** `/search?q={query}`: Permite localizar otros jugadores. Es un endpoint optimizado para búsquedas parciales. Si el parámetro `q` está ausente, el sistema interrumpe la petición con un error **400**.

---

### 🟢 Estados de Presencia
El sistema gestiona la visibilidad social del jugador mediante cuatro estados estándar:
* **CONNECTED:** Estado por defecto al conectar. El usuario es totalmente visible para sus amigos.
* **DISCONNECTED:** Estados informativos para indicar que el usuario no está disponible para interactuar.
* **UNKNOWN:** El usuario aparece como **Desconectado**. Permite jugar de forma privada sin notificar entradas en sesión o cambios de actividad.
* **IN_GAME:** El usuario aparece para sus amigos que está jugando a una partida.

---

## 🃏 Ciclo de Vida de los Mazos (Decks)

La gestión de mazos utiliza una lógica de validación circular para asegurar que ningún jugador entre en partida con cartas que no posee.

* **GET `/decks`**: Recupera todos los mazos guardados por el usuario.
* **POST `/decks`**: Crea una nueva estrategia. El sistema verifica que el nombre sea único para el usuario.
* **PUT `/decks/:deckId`**: Permite la edición completa de un mazo existente (nombre y composición).
* **DELETE `/decks/:deckId`**: Eliminación lógica y física del recurso.

---

## 🎨 Personalización del Campo (Boards)

El sistema de tableros permite a los jugadores expresar su estilo visual en el campo de batalla.

* **Propiedad:** Un usuario solo puede visualizar en su lista (`GET /boards`) aquellos tableros que ha desbloqueado o comprado previamente.
* **Activación:** El endpoint `POST /boards/active` requiere un `boardId`. El sistema no solo valida la existencia del tablero, sino que comprueba que el usuario sea el propietario legal del ítem cosmético antes de marcarlo como activo.

---

## 🛡️ Capas de Validación y Lógica de Negocio

Para mantener la integridad de la base de datos, cada petición atraviesa un pipeline de middlewares especializados:

1.  **Integridad de Formato (`validateUsernameBody`, `validateDeckBody`):** Actúa como primera barrera. Verifica que los strings no sean inyecciones de código, que cumplan con la longitud y que los arrays de IDs sean válidos.
2.  **Validación de Identidad (`isDeckOwner`, `isBoardOwner`):** En operaciones de modificación o selección, estos middlewares confirman que el recurso solicitado (`deckId` o `boardId`) pertenece realmente al `userId` extraído del token.
3.  **Consistencia de Inventario (`hasCardsInCollection`):** Antes de guardar un mazo, el sistema cruza los `cardIds` enviados con el inventario real del usuario. Esta validación es crítica para evitar el uso de cartas no obtenidas.
4.  **Validación de Parámetros (`validateIdParam`):** Asegura que los IDs pasados por la URL (como `:deckId`) sigan el formato interno del sistema (ej. prefijo `d_`) antes de consultar la base de datos.

---

## 🛑 Diccionario de Errores

| Código | Estado | Causa Probable |
| :--- | :--- | :--- |
| **400** | Bad Request | El `username` no cumple el formato, falta el `boardId` o el mazo está vacío. |
| **401** | Unauthorized | Token expirado, inválido o inexistente. |
| **403** | Forbidden | Intento de editar un mazo ajeno, usar cartas no poseídas o activar un tablero no comprado. |
| **404** | Not Found | El `deckId`, el tablero o el perfil solicitado no existen. |
| **500** | Server Error | Fallo inesperado en la persistencia de datos o pérdida de conexión con la DB. |
