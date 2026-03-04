# Diccionario de Datos

## Identificadores Únicos (IDs)

Para facilitar la identificación del tipo de recurso solo con su valor, la API utiliza un sistema de **prefijos obligatorios** en todos sus identificadores. Todos los IDs son cadenas de texto y deben seguir esta estructura:

| Recurso | Prefijo | Ejemplo | Descripción |
| --- | --- | --- | --- |
| **Usuario** | `u_` | `u_abc123` | Identificador único de cuenta de jugador. |
| **Amigo** | `u_` | `u_xyz789` | Utiliza el mismo prefijo que el usuario al ser una referencia a otra cuenta. |
| **Solicitud** | `req_` | `req_def456` | Identificador para solicitudes de amistad pendientes. |
| **Colección** | `col_` | `col_set1` | Referencia a un set o expansión de cartas. |
| **Mazo** | `d_` | `d_mazo01` | Identificador de una configuración de mazo del usuario. |

## Reglas de Validación de IDs

Todos los identificadores mencionados anteriormente deben cumplir con las siguientes restricciones técnicas antes de ser procesados por la lógica de negocio:

* **Seguridad de Caracteres:** Solo se permiten letras (mayúsculas y minúsculas), números y guiones bajos (`_`). Esto se valida mediante la expresión regular `ID_SAFE_REGEX`: `/^[a-zA-Z0-9_]+$/`.
* **Longitud:**
* **Mínima:** 3 caracteres.
* **Máxima:** 30 caracteres.



> **Nota:** El uso de estos prefijos y restricciones evita inyecciones básicas y problemas de caracteres especiales en las URLs de la API.

## Códigos de Sala (Lobby Codes)

A diferencia de los IDs internos de la base de datos, los códigos de sala están diseñados para ser legibles y compartidos fácilmente entre jugadores.

* **Formato:** Deben ser exclusivamente alfanuméricos y en mayúsculas.
* **Longitud:** Entre 4 y 6 caracteres.
* **Validación:** Se utiliza la expresión regular `LOBBY_CODE_REGEX`: `/^[A-Z0-9]{4,6}$/`.

---

### Mantenimiento

Este diccionario se actualizará a medida que se definan nuevos modelos de datos, como los tipos de cartas, efectos y rarezas, una vez que la implementación de la base de datos avance.