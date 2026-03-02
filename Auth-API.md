# 🔐 Autenticación (Auth)

Endpoints públicos para el registro y acceso de usuarios.

### `POST /auth/register`
Registra un nuevo usuario en el sistema.

* **Body:**
    \`\`\`json
    {
      "email": "jugador@ejemplo.com",
      "username": "jugador42",
      "password": "MiPassword123!"
    }
    \`\`\`
* **Respuestas:**
    * \`201 Created\`: Usuario registrado exitosamente.
    * \`400 Bad Request\`: Faltan campos o el email/usuario ya están en uso.

---

### `POST /auth/login`
Inicia sesión y obtiene un token JWT.

* **Body:**
    \`\`\`json
    {
      "email": "jugador@ejemplo.com",
      "password": "MiPassword123!"
    }
    \`\`\`
* **Respuestas:**
    * \`200 OK\`: Devuelve el \`token\` y los datos básicos del \`user\`.
    * \`401 Unauthorized\`: Credenciales inválidas.