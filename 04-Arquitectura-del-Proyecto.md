# Arquitectura del Proyecto

Este documento describe la estructura y organización del código del proyecto Backend.

## Estructura de Directorios

```
Backend/
├── prisma/
│   └── schema.prisma          # Esquema de la base de datos
├── src/
│   ├── controllers/           # Controladores (lógica de endpoints)
│   ├── middlewares/           # Middlewares de Express
│   ├── routes/                # Definición de rutas
│   ├── services/              # Lógica de negocio
│   ├── types/                 # Tipos TypeScript personalizados
│   ├── app.ts                 # Configuración de Express
│   ├── index.ts               # Punto de entrada de la aplicación
│   └── prismaClient.ts        # Cliente de Prisma configurado
├── generated/                 # Código generado por Prisma
├── Dockerfile                 # Configuración de Docker
├── package.json               # Dependencias y scripts
├── prisma.config.ts           # Configuración de Prisma
├── tsconfig.json              # Configuración de TypeScript
└── README.md                  # Documentación básica
```

## Patrón de Arquitectura

El proyecto sigue una arquitectura en capas (Layered Architecture):

### 1. Capa de Rutas (`routes/`)

Define los endpoints de la API y los asocia con los controladores correspondientes.

**Responsabilidades:**

- Definir las rutas HTTP (GET, POST, PUT, DELETE, etc.)
- Vincular rutas con controladores
- Aplicar middlewares específicos a rutas

**Ejemplo:**

```typescript
// routes/userRoutes.ts
router.get('/users', userController.getUsers);
router.post('/users', userController.createUser);
```

### 2. Capa de Controladores (`controllers/`)

Maneja las peticiones HTTP y envía las respuestas. Actúa como intermediario entre las rutas y los servicios.

**Responsabilidades:**

- Recibir y validar datos de entrada
- Llamar a los servicios apropiados
- Formatear y enviar respuestas HTTP
- Manejar errores de manera apropiada

**Ejemplo:**

```typescript
// controllers/userController.ts
export const getUsers = async (req, res) => {
  try {
    const users = await userService.findAll();
    res.json(users);
  } catch (error) {
    res.status(500).json({ error: 'Error al obtener usuarios' });
  }
};
```

### 3. Capa de Servicios (`services/`)

Contiene la lógica de negocio de la aplicación.

**Responsabilidades:**

- Implementar lógica de negocio
- Interactuar con la base de datos a través de Prisma
- Realizar validaciones de negocio
- Coordinar operaciones complejas

**Ejemplo:**

```typescript
// services/userService.ts
export const findAll = async () => {
  return await prisma.user.findMany();
};

export const createUser = async (data) => {
  // Validar datos
  // Crear usuario
  return await prisma.user.create({ data });
};
```

### 4. Capa de Middlewares (`middlewares/`)

Funciones que se ejecutan antes de llegar a los controladores.

**Tipos comunes:**

- Autenticación y autorización
- Validación de datos
- Manejo de errores
- Logging
- CORS

### 5. Capa de Tipos (`types/`)

Define tipos e interfaces TypeScript personalizados para mantener la consistencia de tipos en toda la aplicación.

## Flujo de una Petición HTTP

```
Cliente → Ruta → Middleware(s) → Controlador → Servicio → Prisma → Base de Datos
                                                                          ↓
Cliente ← Respuesta ← Controlador ← Servicio ← Prisma ← Base de Datos
```

## Archivos Principales

### `src/index.ts`

Punto de entrada de la aplicación. Inicia el servidor y gestiona la configuración inicial.

### `src/app.ts`

Configura la aplicación Express:

- Middlewares globales
- Configuración de CORS
- Rutas principales
- Manejo de errores global

### `src/prismaClient.ts`

Exporta una instancia única del cliente de Prisma para ser usada en toda la aplicación (patrón Singleton).

### `prisma/schema.prisma`

Define el esquema de la base de datos usando el lenguaje de definición de Prisma.

## Convenciones de Código

- **Nombres de archivos**: camelCase para archivos TypeScript
- **Nombres de clases/interfaces**: PascalCase
- **Nombres de funciones/variables**: camelCase
- **Constantes**: UPPER_SNAKE_CASE
- **Formato**: Prettier se encarga del formateo automático
- **Lint**: ESLint verifica la calidad del código

## Gestión de Errores

El proyecto implementa un sistema centralizado de manejo de errores:

1. Los servicios lanzan errores específicos
2. Los controladores capturan y formatean estos errores
3. Un middleware global maneja errores no capturados

## Base de Datos

- **ORM**: Prisma
- **Base de datos**: PostgreSQL (Supabase)
- **Migraciones**: Gestionadas por Prisma Migrate
- **Cliente**: Generado automáticamente por Prisma

Para más detalles, consulta [Base de Datos](05-Base-de-Datos).

## Próximos Pasos

- Aprende cómo desarrollar en el proyecto: [Desarrollo](03-Desarrollo)
- Entiende la configuración de la base de datos: [Base de Datos](05-Base-de-Datos)
