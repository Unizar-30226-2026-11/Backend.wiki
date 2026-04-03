# 🔐 Guía de Autenticación (Auth) y Sesiones

Esta sección detalla el funcionamiento del sistema de identidad, seguridad y reconexión de partidas de la API. Utilizamos **JSON Web Tokens (JWT)** para gestionar sesiones de forma eficiente, combinando la escalabilidad de un sistema *stateless* con la persistencia en tiempo real mediante **Redis**.

## 🎫 Tipos de Tokens

Para garantizar un entorno seguro y optimizar el rendimiento, el sistema diferencia entre dos tipos de credenciales:

* **Token de Aplicación (Auth Token):** Obtenido en el `/login`. Es de larga duración y se usa para interactuar con la API general (tienda, perfil, amigos). Se envía en el header `Authorization`.
* **Ticket de Conexión (WS Token):** Obtenido en `/join` o `/refresh-session`. Es de **corta duración (2~3 min)** y sirve exclusivamente para autenticarse al establecer la conexión mediante Sockets. Incluye el `lobbyCode` en su interior para asegurar que el usuario entra a la sala correcta.

---

## 🚀 Endpoints de Autenticación

### `POST /api/auth/register` (Público)
Registra un nuevo usuario en el sistema.

* **Cuerpo de la petición (JSON):**
```json
{
  "email": "jugador@ejemplo.com",
  "username": "jugador42",
  "password": "MiPassword123!"
}
```
* **Respuestas:**
    * `201 Created`: Usuario registrado con éxito.
    * `400 Bad Request`: Datos incompletos o el email/username ya están en uso.

### `POST /api/auth/login` (Público)
Intercambia credenciales por un Token de Aplicación.

* **Cuerpo de la petición (JSON):**
```json
{
  "email": "jugador@ejemplo.com",
  "password": "MiPassword123!"
}
```
* **Respuestas:**
    * `200 OK`: Devuelve el `token` de aplicación y los datos básicos del usuario.
    * `401 Unauthorized`: Credenciales inválidas.

### `POST /api/auth/refresh-session` 🆕 (Protegido)
Este endpoint es vital para la resiliencia de la App. Debe llamarse siempre que la aplicación se cargue de cero (F5 o nueva pestaña) para recuperar una partida en curso.

* **Seguridad:** Requiere Token de Aplicación en el header (`Bearer`).
* **Lógica:** Consulta en Redis si el `userId` tiene una sesión de juego activa.
* **Respuesta (JSON):**
```json
{
  "message": "Sesión recuperada exitosamente.",
  "wsToken": "ey...", // Token temporal para el Socket
  "lobbyCode": "SALA-XYZ", // null si no hay sesión activa
  "activeSession": true // false si no hay partida pendiente
}
```

---

## 🔄 Flujo de Identidad y Reconexión

El sistema está diseñado para que una desconexión accidental no arruine la experiencia del usuario.



1.  **Registro/Login:** El usuario obtiene su **Auth Token**.
2.  **Unirse a Partida:** Al entrar en un lobby (`/join`), el servidor registra la sesión en Redis y genera un **WS Token**.
3.  **Desconexión:** Si el usuario cierra la pestaña o pierde conexión, la sesión **permanece en Redis**.
4.  **Reconexión (F5):**
    * El Frontend carga y llama automáticamente a `/api/auth/refresh-session`.
    * Si existe una sesión activa, recibe el `lobbyCode` y el nuevo `wsToken`.
    * El Frontend conecta el Socket y redirige al usuario directamente al tablero de juego sin pasar por el menú.

---

## 🛠️ Uso del Token (JWT) en Cabeceras

Para acceder a cualquier ruta protegida (ej. `/api/users/profile`, `/api/auth/refresh-session`), es obligatorio enviar el token de aplicación en el esquema **Bearer**:

```http
Authorization: Bearer <tu_token_de_login_aquí>
```

> ⚠️ **Nota de Seguridad:** Si el token falta, está mal formado o no incluye el prefijo `Bearer `, el servidor rechazará la petición con un error 401.

---

## ⚙️ Persistencia de Sesión (Redis) y Middleware

### El Middleware de Autenticación
El guardián `authenticate` intercepta las peticiones para:
1.  **Validar Formato:** Revisa el header `Authorization`.
2.  **Verificar Firma:** Comprueba la autenticidad con la clave `JWT_SECRET`.
3.  **Inyectar Contexto:** Decodifica el `id` y `username` en el objeto `req.user`.

### Gestión en Redis
El sistema utiliza un "puntero" rápido en Redis para gestionar el estado de juego:
* **Key:** `user:session:{userId}`
* **Ciclo de vida:** Se crea al unirse a un lobby y se elimina automáticamente cuando la partida finaliza o el jugador abandona voluntariamente (botón "Salir").

---

## 🛑 Gestión de Errores

| Código | Error | Causa Probable | Acción del Frontend |
| :--- | :--- | :--- | :--- |
| **401** | `Unauthorized` | Token expirado o inválido. | Redirigir a pantalla de Login. |
| **200** | `activeSession: false` | El usuario no tiene partidas pendientes. | Cargar el Menú Principal (Lobby List). |
| **400** | `Bad Request` | Faltan campos en el registro o login. | Mostrar mensaje de error en formulario. |
| **500** | `Error en Redis` | Fallo de infraestructura. | Reintentar la petición en unos segundos. |
