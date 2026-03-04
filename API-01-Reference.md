# Referencia de la API REST

Bienvenido a la documentación de la API del juego. Toda la API está construida sobre Express.js y devuelve respuestas en formato JSON.

## 🔗 URL Base
Todas las rutas indicadas en esta documentación son relativas a la URL base de la API:
```text
http://localhost:3000/api
```

## 🔒 Autenticación
La mayoría de los endpoints requieren autenticación mediante **JWT (JSON Web Token)**. Para acceder a ellos, debes incluir el token en la cabecera HTTP `Authorization` usando el esquema `Bearer`:
```http
Authorization: Bearer <tu_token_jwt>
```

## 🏷️ Formato de IDs (Prefijos)
La API utiliza un sistema de validación estricto para los identificadores. Cada tipo de recurso tiene un prefijo específico:
* **Usuarios / Amigos**: `u_` (ej. *u_abc123*)
* **Colecciones**: `col_` (ej. *col_set1*)
* **Mazos (Decks)**: `d_` (ej. *d_xyz789*)
* **Solicitudes (Requests)**: `req_` (ej. *req_def456*)
* **Códigos de Sala (Lobby)**: 4 a 6 caracteres alfanuméricos en mayúsculas (ej. *A1B2*)

Para más detalles sobre reglas de validación y restricciones de formato, consulta el [Diccionario de Datos](06-Diccionario-de-Datos).
## 📚 Módulos de la API
* [Autenticación (Auth)](API-02-Auth)
* [Usuarios (Users)](API-03-Users)
* [Amigos (Friends)](API-04-Friends)
* [Tienda (Shop)](API-05-Shop)
* [Colecciones (Collections)](API-06-Collections)
* [Salas (Lobbies)](API-07-Lobbies)