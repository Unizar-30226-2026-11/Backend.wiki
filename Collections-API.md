# 🎴 Colecciones (Collections)
*Requieren Autenticación (Bearer Token)*

Rutas de sólo lectura para consultar la metadata base del juego (Expansiones y Cartas).

### `GET /collections`
Obtiene una lista con toda la información de las colecciones/sets de cartas disponibles en el juego.

### `GET /collections/:collectionId/cards`
Obtiene el catálogo completo de cartas que pertenecen a una colección específica.
* **Parámetros de URL:** \`collectionId\` (Debe empezar por \`col_\`, ej: \`col_base\`).