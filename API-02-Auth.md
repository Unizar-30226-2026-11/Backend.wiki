# 🔐 Guía de Autenticación (Auth)

Esta sección detalla el funcionamiento del sistema de identidad y seguridad de la API. Utilizamos **JSON Web Tokens (JWT)** para gestionar sesiones de forma **stateless** (sin estado), garantizando escalabilidad y seguridad.

## 🚀 Endpoints Públicos

Estos endpoints no requieren token de autenticación y son la puerta de entrada al sistema.

### `POST /api/auth/register`

Registra un nuevo usuario.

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



### `POST /api/auth/login`

Intercambia credenciales por un token de acceso.

* **Cuerpo de la petición (JSON):**
```json
{
  "email": "jugador@ejemplo.com",
  "password": "MiPassword123!"
}

```


* **Respuestas:**
* `200 OK`: Devuelve el `token` y los datos básicos del `user`.
* `401 Unauthorized`: Credenciales inválidas.



---

## 🔄 Flujo de Identidad

El acceso a los recursos protegidos sigue este orden lógico:

1. **Registro:** El usuario crea una cuenta en `/api/auth/register`.
2. **Autenticación:** El usuario envía sus credenciales a `/api/auth/login` y recibe un **JWT**.
3. **Autorización:** El cliente guarda el token y lo incluye en la cabecera de cada petición a rutas protegidas.

---

## 🛠️ Uso del Token (JWT)

Para acceder a rutas protegidas (ej. `/api/users/profile`, `/api/friends`), es obligatorio enviar el token obtenido en el login.

### Formato de la Cabecera

Se utiliza el esquema **Bearer**. Es imprescindible incluir el prefijo seguido de un espacio y el token:

```http
Authorization: Bearer <tu_token_aquí>

```

> ⚠️ **Nota de Seguridad:** Si el token falta, está mal formado o no incluye el prefijo `Bearer `, el servidor rechazará la petición automáticamente.

---

## ⚙️ El Middleware de Autenticación

La seguridad reside en el middleware `authenticate`, que actúa como un guardián interceptando la petición:

1. **Validación de Formato:** Revisa que el header `Authorization` exista y sea válido.
2. **Verificación de Firma:** Comprueba que el token sea auténtico utilizando la clave secreta `JWT_SECRET`.
3. **Inyección de Contexto:** Una vez validado, el middleware decodifica el `id` y `username` del usuario y los inyecta en el objeto `req.user`.
* *Ventaja:* Los controladores posteriores ya saben quién realiza la acción sin tener que consultar la base de datos de nuevo.



---

## 🛑 Gestión de Errores Comunes

| Código | Error | Causa Probable |
| --- | --- | --- |
| **401** | `Token Expirado` | El tiempo de vida del token terminó. El usuario debe re-loguearse. |
| **401** | `Token Inválido` | El token ha sido manipulado o el formato es incorrecto. |
| **401** | `Acceso Denegado` | No se envió ningún token en las cabeceras. |
| **400** | `Bad Request` | Faltan campos obligatorios en el registro o login. |
