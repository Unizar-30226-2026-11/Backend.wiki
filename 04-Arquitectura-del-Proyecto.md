# Arquitectura del Proyecto

Este documento describe la estructura y organización del código del proyecto Backend.

## Estructura de Directorios

```
Backend/
├── prisma/
│   └── schema.prisma              # Esquema de la base de datos (PostgreSQL)
├── src/
│   ├── config/
│   │   └── swagger.ts             # Configuración de Swagger/OpenAPI
│   ├── constants/
│   │   ├── id-prefixes.ts         # Prefijos para IDs de entidades
│   │   ├── validation.ts          # Constantes de validación
│   │   └── index.ts               # Re-exportaciones
│   ├── controllers/               # Controladores (lógica de endpoints)
│   │   ├── auth.controller.ts
│   │   ├── collection.controller.ts
│   │   ├── friend.controller.ts
│   │   ├── lobby.controller.ts
│   │   ├── shop.controller.ts
│   │   ├── user.controller.ts
│   │   └── index.ts
│   ├── lib/
│   │   ├── prisma.ts              # Cliente Prisma singleton
│   │   └── redis.ts               # Cliente Redis
│   ├── middlewares/               # Middlewares de Express
│   │   ├── auth.middleware.ts     # Autenticación JWT
│   │   ├── ownership.middleware.ts # Validación de propiedad de recursos
│   │   ├── validators.middleware.ts# Validación de datos de entrada
│   │   └── index.ts
│   ├── routes/                    # Definición de rutas
│   │   ├── auth.routes.ts
│   │   ├── collection.routes.ts
│   │   ├── friend.routes.ts
│   │   ├── lobby.routes.ts
│   │   ├── shop.routes.ts
│   │   ├── user.routes.ts
│   │   └── index.ts
│   ├── services/                  # Lógica de negocio
│   │   ├── auth.service.ts
│   │   ├── collection.service.ts
│   │   ├── friend.service.ts
│   │   ├── lobby.service.ts
│   │   ├── shop.service.ts
│   │   ├── user.service.ts
│   │   └── index.ts
│   ├── types/
│   │   ├── auth.types.ts          # Tipos para peticiones autenticadas
│   │   └── index.ts
│   ├── utils/
│   │   ├── lockManager.ts         # Gestor de bloqueos para transacciones
│   │   └── index.ts
│   ├── app.ts                     # Configuración de Express
│   └── index.ts                   # Punto de entrada de la aplicación
├── generated/
│   └── prisma/                    # Cliente Prisma generado automáticamente
├── Dockerfile                     # Configuración de Docker
├── package.json                   # Dependencias y scripts
├── prisma.config.ts               # Configuración de Prisma
├── tsconfig.json                  # Configuración de TypeScript
├── eslint.config.mjs              # Configuración de ESLint
└── README.md                      # Documentación básica
```

## Patrón de Arquitectura

El proyecto sigue una arquitectura en capas (Layered Architecture):

```
Petición HTTP
     ↓
[ Rutas ]         →  Definen los endpoints y aplican middlewares
     ↓
[ Middlewares ]   →  Autenticación, validación, permisos
     ↓
[ Controladores ] →  Reciben la petición, llaman a servicios y responden
     ↓
[ Servicios ]     →  Lógica de negocio e interacción con la base de datos
     ↓
[ Prisma / Redis ]→  Acceso a datos
```

### 1. Capa de Rutas (`routes/`)

Define los endpoints de la API, los agrupa por dominio y les asocia middlewares y controladores.

**Rutas registradas bajo `/api`:**

| Prefijo        | Módulo      | Descripción                           |
| -------------- | ----------- | ------------------------------------- |
| `/auth`        | Auth        | Registro e inicio de sesión           |
| `/users`       | Users       | Perfil, economía, cartas y mazos      |
| `/friends`     | Friends     | Amigos y solicitudes de amistad       |
| `/lobbies`     | Lobbies     | Creación y búsqueda de salas de juego |
| `/shop`        | Shop        | Catálogo de artículos y compras       |
| `/collections` | Collections | Colecciones de cartas del juego       |

**Ejemplo:**

```typescript
// routes/user.routes.ts
router.get('/profile', authenticate, userController.getProfile);
router.post('/decks', authenticate, isDeckOwner, userController.createDeck);
```

### 2. Capa de Controladores (`controllers/`)

Maneja las peticiones HTTP y envía las respuestas. Actúa como intermediario entre las rutas y los servicios.

**Responsabilidades:**

- Extraer y validar datos del `req` (params, body, query)
- Llamar al servicio correspondiente
- Formatear y enviar la respuesta HTTP
- Capturar errores y devolver el código de estado adecuado

**Ejemplo:**

```typescript
// controllers/user.controller.ts
export const getProfile = async (req: AuthenticatedRequest, res: Response) => {
  try {
    const user = await UserService.getUserById(req.user!.id);
    res.json(user);
  } catch (error) {
    res.status(500).json({ message: 'Error al obtener el perfil.' });
  }
};
```

### 3. Capa de Servicios (`services/`)

Contiene toda la lógica de negocio de la aplicación e interactúa con Prisma y Redis.

**Responsabilidades:**

- Implementar lógica de negocio
- Realizar consultas a la base de datos mediante Prisma
- Interactuar con Redis para caché o estado en tiempo real
- Coordinar operaciones complejas y lanzar errores específicos

**Ejemplo:**

```typescript
// services/shop.service.ts
export const purchaseItem = async (userId: string, itemId: string) => {
  // Verificar fondos, descontar monedas, añadir ítem al inventario
  return await prisma.$transaction([...]);
};
```

### 4. Capa de Middlewares (`middlewares/`)

Funciones que se ejecutan antes de llegar al controlador para verificar condiciones previas.

| Middleware             | Función                                                          |
| ---------------------- | ---------------------------------------------------------------- |
| `authenticate`         | Verifica el JWT del header `Authorization: Bearer <token>`       |
| `isDeckOwner`          | Comprueba que el mazo indicado en `:deckId` pertenece al usuario |
| `hasCardsInCollection` | Valida que el usuario posee todas las cartas del `body.cardIds`  |
| `checkItemNotOwned`    | Impide comprar un artículo que el usuario ya posee               |
| `validators`           | Validaciones de formato y datos de entrada con esquemas          |

**Ejemplo de aplicación en ruta:**

```typescript
router.post(
  '/decks/:deckId/cards',
  authenticate, // 1. ¿Está autenticado?
  isDeckOwner, // 2. ¿Es su mazo?
  hasCardsInCollection, // 3. ¿Tiene esas cartas?
  deckController.addCards,
);
```

### 5. Capa de Tipos (`types/`)

Define tipos e interfaces TypeScript personalizados para mantener la consistencia en toda la aplicación.

**`AuthenticatedRequest`**: Extiende `Request` de Express para incluir el payload del usuario autenticado.

```typescript
export interface AuthenticatedRequest extends Request {
  user?: {
    id: string;
    username: string;
  };
}
```

## Módulos Auxiliares

### `lib/prisma.ts` — Cliente Prisma Singleton

Exporta una única instancia de `PrismaClient` reutilizada en toda la aplicación. En desarrollo, la instancia se guarda en `global` para evitar que los hot-reloads generen múltiples conexiones.

```typescript
export const prisma =
  globalForPrisma.prisma || new PrismaClient({ log: ['query'] });
if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;
```

### `lib/redis.ts` — Cliente Redis

Configura y exporta el cliente de Redis, leyendo la URL de conexión desde la variable de entorno `REDIS_URL`.

### `utils/lockManager.ts` — Gestor de Bloqueos

Previene condiciones de carrera en operaciones de compra o transacciones concurrentes del mismo usuario. Usa un `Set` en memoria para registrar qué usuarios tienen una operación en curso.

```typescript
LockManager.acquire(userId); // Devuelve false si ya hay un bloqueo activo
LockManager.release(userId); // Libera el bloqueo al finalizar
```

### `constants/id-prefixes.ts` — Prefijos de IDs

Define los prefijos utilizados para identificar el tipo de entidad a partir de su ID:

| Constante                | Prefijo | Entidad              |
| ------------------------ | ------- | -------------------- |
| `ID_PREFIXES.USER`       | `u_`    | Usuario              |
| `ID_PREFIXES.FRIEND`     | `u_`    | Amigo                |
| `ID_PREFIXES.REQUEST`    | `req_`  | Solicitud de amistad |
| `ID_PREFIXES.COLLECTION` | `col_`  | Colección            |
| `ID_PREFIXES.DECK`       | `d_`    | Mazo                 |

### `config/swagger.ts` — Documentación API

Genera la especificación OpenAPI 3.0 a partir de los comentarios JSDoc en los archivos de rutas. Accesible en `/api-docs` durante el desarrollo.

**Grupos de endpoints documentados:** Auth, Users, Friends, Lobbies, Shop, Collections.

## Flujo de una Petición HTTP

```
Cliente
  │
  ▼
POST /api/shop/buy
  │
  ▼
[ authenticate ]        → Verifica JWT → extrae req.user
  │
  ▼
[ checkItemNotOwned ]   → Consulta BD → rechaza si ya lo posee
  │
  ▼
[ ShopController ]      → Llama a ShopService.purchaseItem()
  │
  ▼
[ ShopService ]         → LockManager.acquire() → transacción Prisma → LockManager.release()
  │
  ▼
[ Prisma ]              → Escribe en PostgreSQL
  │
  ▼
Respuesta JSON al cliente
```

## Archivos Raíz Principales

### `src/index.ts`

Punto de entrada. Llama a `bootstrap()`, que inicia el servidor Express (y opcionalmente conecta Prisma y Redis). Usa el puerto de `process.env.PORT` o `3000` por defecto.

### `src/app.ts`

Configura la aplicación Express con los siguientes middlewares globales:

| Middleware       | Paquete              | Función                               |
| ---------------- | -------------------- | ------------------------------------- |
| `helmet()`       | `helmet`             | Securiza headers HTTP                 |
| `cors()`         | `cors`               | Habilita CORS                         |
| `morgan('dev')`  | `morgan`             | Logs de peticiones en consola         |
| `express.json()` | Express built-in     | Parsea el body JSON                   |
| Swagger UI       | `swagger-ui-express` | Sirve la documentación en `/api-docs` |

### `prisma/schema.prisma`

Define el esquema de la base de datos. Usa PostgreSQL como proveedor y genera el cliente en `generated/prisma/`.

## Scripts Disponibles

```bash
npm run dev        # Servidor en modo desarrollo con hot-reload (ts-node-dev)
npm run build      # Compila TypeScript a JavaScript en dist/
npm run lint       # Analiza el código con ESLint
npm run lint:fix   # Corrige automáticamente los errores de linting
npm run format     # Formatea el código con Prettier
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
- **Lint**: ESLint con `@typescript-eslint` y `eslint-plugin-simple-import-sort`

## Gestión de Errores

1. Los **servicios** lanzan errores con mensajes descriptivos.
2. Los **controladores** los capturan con `try/catch` y devuelven el código HTTP apropiado.
3. Un **middleware global** en `app.ts` actúa como red de seguridad para errores no capturados, devolviendo `500`.
4. Los **middlewares de autenticación y propiedad** devuelven `401`, `403` o `404` antes de llegar al controlador.


## Base de Datos

- **ORM**: Prisma
- **Base de datos**: PostgreSQL (Supabase)
- **Migraciones**: Gestionadas por Prisma Migrate
- **Cliente**: Generado automáticamente por Prisma

Para más detalles, consulta [Base de Datos](05-Base-de-Datos).

## Próximos Pasos

- Aprende cómo desarrollar en el proyecto: [Desarrollo](03-Desarrollo)
- Entiende la configuración de la base de datos: [Base de Datos](05-Base-de-Datos)
