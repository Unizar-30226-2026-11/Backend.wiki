# Arquitectura del Proyecto

Este documento describe la estructura y organización del código del proyecto Backend.

## Estructura de Directorios

```
Backend/
├── prisma/
│   └── schema.prisma              # Esquema de la base de datos (PostgreSQL)
├── src/
│   ├── app.ts                     # Configuración de Express
│   ├── index.ts                   # Punto de entrada de la aplicación
│   ├── api/
│   │   ├── config/
│   │   │   └── swagger.ts         # Configuración de Swagger/OpenAPI
│   │   ├── controllers/           # Controladores (lógica de endpoints)
│   │   │   ├── auth.controller.ts
│   │   │   ├── collection.controller.ts
│   │   │   ├── friend.controller.ts
│   │   │   ├── lobby.controller.ts
│   │   │   ├── shop.controller.ts
│   │   │   ├── user.controller.ts
│   │   │   └── index.ts
│   │   ├── middlewares/           # Middlewares de Express
│   │   │   ├── auth.middleware.ts     # Autenticación JWT
│   │   │   ├── ownership.middleware.ts # Validación de propiedad
│   │   │   ├── validators.middleware.ts# Validación de datos
│   │   │   └── index.ts
│   │   └── routes/                # Definición de rutas
│   │       ├── auth.routes.ts
│   │       ├── collection.routes.ts
│   │       ├── friend.routes.ts
│   │       ├── lobby.routes.ts
│   │       ├── shop.routes.ts
│   │       ├── user.routes.ts
│   │       └── index.ts
│   ├── core/                      # Motor de juego
│   │   ├── engines/
│   │   │   ├── dixit.engine.ts    # Motor de Dixit
│   │   │   ├── index.ts
│   │   │   └── __tests__/
│   │   │       ├── dixit.engine.test.ts
│   │   │       └── stella.engine.test.ts
│   │   └── strategy/
│   │       ├── core.strategy.ts
│   │       ├── standard.strategy.ts   # Estrategia estándar Dixit
│   │       ├── stella.strategy.ts     # Estrategia Stella
│   │       └── index.ts
│   ├── infrastructure/            # Conexiones a servicios externos
│   │   ├── prisma.ts              # Cliente Prisma
│   │   └── redis.ts               # Cliente Redis
│   ├── services/                  # Lógica de negocio
│   │   ├── auth.service.ts
│   │   ├── collection.service.ts
│   │   ├── friend.service.ts
│   │   ├── game.service.ts        # Lógica de juego
│   │   ├── lobby.service.ts
│   │   ├── shop.service.ts
│   │   ├── user.service.ts
│   │   ├── index.ts
│   │   └── __tests__/
│   │       ├── auth.service.test.ts
│   │       ├── collection.service.test.ts
│   │       ├── friend.service.test.ts
│   │       └── user.service.test.ts
│   ├── shared/                    # Código compartido
│   │   ├── constants/
│   │   │   ├── id-prefixes.ts     # Prefijos para IDs de entidades
│   │   │   ├── validation.ts      # Constantes de validación
│   │   │   └── index.ts
│   │   ├── types/
│   │   │   ├── auth.types.ts      # Tipos para autenticación
│   │   │   ├── game.types.ts      # Tipos del juego
│   │   │   └── index.ts
│   │   └── utils/
│   │       ├── lockManager.ts     # Gestor de bloqueos
│   │       └── index.ts
│   └── sockets/                   # WebSockets en tiempo real
│       ├── events/
│       │   └── index.ts
│       └── handlers/
│           └── index.ts
├── Dockerfile                     # Configuración de Docker
├── docker-compose.yml             # Configuración Docker Compose
├── package.json                   # Dependencias y scripts
├── prisma.config.ts               # Configuración de Prisma
├── tsconfig.json                  # Configuración de TypeScript
├── eslint.config.mjs              # Configuración de ESLint
└── README.md                      # Documentación básica
```

## Patrón de Arquitectura

El proyecto sigue una arquitectura en capas (Layered Architecture) con separación clara entre la API REST y el motor de juego:

```
Petición HTTP
     ↓
[ Rutas ]         →  Definen endpoints y aplican middlewares
     ↓
[ Middlewares ]   →  Autenticación, validación, permisos
     ↓
[ Controladores ] →  Reciben peticiones y responden
     ↓
[ Servicios ]     →  Lógica de negocio
     ↓
[ Infrastructure ]→  Prisma (BD) / Redis (caché)
```

### 1. Capa de Rutas (`api/routes/`)

Define los endpoints de la API, agrupa por dominio y asocia middlewares y controladores.

**Rutas registradas bajo `/api`:**

| Prefijo        | Módulo      | Descripción                           |
| -------------- | ----------- | ------------------------------------- |
| `/auth`        | Auth        | Registro e inicio de sesión           |
| `/users`       | Users       | Perfil, economía, cartas y mazos      |
| `/friends`     | Friends     | Amigos y solicitudes de amistad       |
| `/lobbies`     | Lobbies     | Creación y búsqueda de salas de juego |
| `/shop`        | Shop        | Catálogo de artículos y compras       |
| `/collections` | Collections | Colecciones de cartas del juego       |

### 2. Capa de Controladores (`api/controllers/`)

Maneja peticiones HTTP y envía respuestas. Actúa como intermediario entre rutas y servicios.

**Responsabilidades:**

- Extraer y validar datos del `req` (params, body, query)
- Llamar al servicio correspondiente
- Formatear y enviar la respuesta HTTP
- Capturar errores y devolver el código de estado adecuado

### 3. Capa de Servicios (`services/`)

Contiene la lógica de negocio e interactúa con Prisma y Redis.

**Responsabilidades:**

- Implementar lógica de negocio
- Realizar consultas a base de datos mediante Prisma
- Interactuar con Redis para caché o estado en tiempo real
- Coordinar operaciones complejas

**Servicios principales:**

- `auth.service.ts` — Autenticación y JWT
- `user.service.ts` — Gestión de usuarios
- `friend.service.ts` — Sistema de amigos
- `collection.service.ts` — Colecciones de cartas
- `lobby.service.ts` — Salas de juego
- `shop.service.ts` — Tienda de objetos
- `game.service.ts` — Lógica del juego

### 4. Capa de Middlewares (`api/middlewares/`)

Funciones que se ejecutan antes del controlador para verificar condiciones previas.

| Middleware             | Función                                                          |
| ---------------------- | ---------------------------------------------------------------- |
| `authenticate`         | Verifica JWT del header `Authorization: Bearer <token>`          |
| `ownership`            | Comprueba que el recurso pertenece al usuario autenticado        |
| `validators`           | Validaciones de formato y datos de entrada con esquemas          |

### 5. Capa de Tipos (`shared/types/`)

Define interfaces TypeScript personalizadas para consistencia en toda la aplicación.

- `auth.types.ts` — Tipos para autenticación
- `game.types.ts` — Tipos del motor de juego

## Módulos Principalesconstructores

### `infrastructure/prisma.ts` — Cliente Prisma

Exporta una instancia singleton de `PrismaClient` reutilizada en toda la aplicación. En desarrollo, se guarda en `global` para evitar múltiples conexiones en hot-reload.

### `infrastructure/redis.ts` — Cliente Redis

Configura y exporta el cliente Redis, leyendo la URL desde `REDIS_URL`.

### `shared/utils/lockManager.ts` — Gestor de Bloqueos

Previene condiciones de carrera en operaciones concurrentes. Usa un `Set` en memoria para registrar usuarios con operaciones activas.

```typescript
LockManager.acquire(userId);  // Devuelve false si hay bloqueo
LockManager.release(userId);  // Libera el bloqueo
```

### `shared/constants/id-prefixes.ts` — Prefijos de IDs

Define prefijos para identificar tipos de entidades:

| Constante                | Prefijo | Entidad              |
| ------------------------ | ------- | -------------------- |
| `ID_PREFIXES.USER`       | `u_`    | Usuario              |
| `ID_PREFIXES.FRIEND`     | `u_`    | Amigo                |
| `ID_PREFIXES.REQUEST`    | `req_`  | Solicitud de amistad |
| `ID_PREFIXES.COLLECTION` | `col_`  | Colección            |
| `ID_PREFIXES.DECK`       | `d_`    | Mazo                 |

### `api/config/swagger.ts` — Documentación API

Genera especificación OpenAPI 3.0 a partir de comentarios JSDoc. Accesible en `/api-docs` durante desarrollo.

## Motor de Juego (`core/`)

La lógica del juego está completamente separada de la API REST e implementada como un **motor de estado inmutable** en `core/engines/dixit.engine.ts`.

### Componentes Principales

| Componente | Ubicación | Descripción |
| --- | --- | --- |
| **Motor Dixit** | `core/engines/dixit.engine.ts` | Núcleo que procesa transiciones de estado de manera inmutable |
| **Core Strategy** | `core/strategy/core.strategy.ts` | Abstracción base para diferentes modos de juego |
| **Standard Strategy** | `core/strategy/standard.strategy.ts` | Implementación de Dixit estándar |
| **Stella Strategy** | `core/strategy/stella.strategy.ts` | Implementación de Stella: Dixit Universe |
| **Tests** | `core/engines/__tests__/` | Tests unitarios del motor |

### Conceptos Clave

- **Inmutabilidad**: El motor nunca modifica estado directamente, siempre clona
- **Enrutamiento**: El motor decide si maneja acciones globalmente o las delega a la estrategia activa
- **Tipado Seguro**: Uniones discriminadas de TypeScript para coherencia
- **Resiliencia**: Maneja reconexiones, desconexiones y pausas

## WebSockets en Tiempo Real (`sockets/`)

Maneja comunicación en tiempo real durante partidas:

- `sockets/events/` — Definición de eventos
- `sockets/handlers/` — Manejadores de eventos

## Archivos Raíz Principales

### index.ts

Punto de entrada. Inicia el servidor Express y opcionalmente conecta Prisma y Redis. Usa `process.env.PORT` (por defecto 3000).

### app.ts

Configura la aplicación Express con middlewares globales:

| Middleware       | Función                               |
| ---------------- | ------------------------------------- |
| `helmet()`       | Securiza headers HTTP                 |
| `cors()`         | Habilita CORS                         |
| `morgan('dev')`  | Logs de peticiones en consola         |
| `express.json()` | Parsea body JSON                      |
| Swagger UI       | Documentación en `/api-docs`          |

## Scripts Disponibles

```bash
npm run dev        # Servidor en modo desarrollo con hot-reload
npm run build      # Compila TypeScript a JavaScript
npm run lint       # Analiza código con ESLint
npm run lint:fix   # Corrige errores de linting
npm run format     # Formatea código con Prettier
```

## Stack Tecnológico

| Categoría     | Tecnología            | Versión |
| ------------- | --------------------- | ------- |
| Runtime       | Node.js + TypeScript  | TS ^5.9 |
| Framework     | Express               | ^5.2    |
| ORM           | Prisma                | ^7.4    |
| Base de datos | PostgreSQL            | —       |
| Caché / RT    | Redis                 | ^5.11   |
| Autenticación | JWT (`jsonwebtoken`)  | ^9.0    |
| Hashing       | `bcrypt`              | ^6.0    |
| WebSockets    | Socket.io             | —       |
| Documentación | Swagger (OpenAPI 3.0) | —       |
| Seguridad     | `helmet`, `cors`      | —       |
| Logging       | `morgan`              | —       |
| Linting       | ESLint + Prettier     | —       |

## Convenciones de Código

- **Nombres de archivos**: `kebab-case` para módulos (`auth.service.ts`)
- **Interfaces y tipos**: `PascalCase` (`AuthenticatedRequest`)
- **Funciones y variables**: `camelCase`
- **Constantes globales**: `UPPER_SNAKE_CASE` (`ID_PREFIXES`)
- **Formato automático**: Prettier
- **Lint**: ESLint con `@typescript-eslint`

## Gestión de Errores

1. Los **servicios** lanzan errores con mensajes descriptivos
2. Los **controladores** los capturan con `try/catch` y devuelven código HTTP apropiadostructor
3. Un **middleware global** en `app.ts` captura errores no manejados (500)
4. Los **middlewares de autenticación** devuelven `401`, `403` o `404`


## Próximos Pasos

- Aprende sobre la lógica del juego: [Game Core — Motor de Juego](Core-02-Dixit-Engine)
- Aprende cómo desarrollar en el proyecto: [Desarrollo](03-Desarrollo)
- Entiende la configuración de la base de datos: [Base de Datos](Base-de-Datos-General)