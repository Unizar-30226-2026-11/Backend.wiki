# 🎴 Colecciones y Catálogo (Collections)

Esta sección de la API es de **solo lectura** y permite consultar la metadata base del juego. Aquí es donde reside la "enciclopedia" de cartas y expansiones disponibles.

> 🔒 **Seguridad:** Todas estas rutas requieren **Autenticación (Bearer Token)** para evitar el scraping masivo de datos por agentes externos.

---

## 🛰️ Endpoints de Consulta

### `GET /api/collections`

Obtiene la lista completa de todas las colecciones (sets o expansiones) activas en el sistema.

* **Información devuelta:** Metadata de los sets, incluyendo nombre, fecha de lanzamiento y el número total de cartas que lo componen.
* **Uso ideal:** Pantallas de selección de expansión o filtros de búsqueda global.

### `GET /api/collections/:collectionId/cards`

Lista todas las cartas que pertenecen a un set específico.

* **Parámetros de URL:** `collectionId`: El identificador único del set.
* **Validación obligatoria:** El ID debe seguir el patrón de nomenclatura interno y empezar por el prefijo `col_` (ejemplo: `col_base`, `col_expansion_fuego`).

---

## 🏗️ Estructura y Organización

El sistema está jerarquizado para facilitar la escalabilidad a medida que se añaden nuevas temporadas o expansiones:

1. **Colecciones (Sets):** Actúan como contenedores temáticos. Permiten segmentar el contenido (ej. "Set Inicial" vs "Expansión de Fuego") y gestionar lanzamientos temporales.
2. **Cartas:** Cada carta está vinculada a una colección única, detallando sus atributos de combate, rareza y tipo.

---

## 🛠️ Reglas Técnicas y Validación

A diferencia de otros módulos, el sistema de colecciones pone especial énfasis en la integridad de las rutas:

* **Prefijado Estricto:** El middleware de validación rechazará cualquier petición a `/cards` si el `collectionId` no comienza con `col_`. Esto previene colisiones de IDs y mejora la legibilidad de los logs.
* **Diferencia con el Inventario:** Es importante no confundir estos endpoints con el inventario del usuario.
* `/collections` muestra qué cartas **existen** en el juego.
* `/users/inventory` muestra qué cartas **posee** el jugador.



---

## 🛑 Gestión de Errores

| Código | Estado | Causa Probable |
| --- | --- | --- |
| **401** | `Unauthorized` | No se proporcionó un token válido. |
| **404** | `Not Found` | El `collectionId` no existe en la base de datos. |
| **400** | `Bad Request` | El ID proporcionado no cumple con el formato `col_...`. |
