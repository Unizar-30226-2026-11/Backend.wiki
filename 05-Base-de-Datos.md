# 🗄️ Documentación de Datos

Este sistema utiliza una arquitectura híbrida para maximizar el rendimiento: **PostgreSQL** como almacenamiento persistente y **Redis** como capa de aceleración mediante caché.

## 🚀 Estrategia de Caché (Redis + Pattern Cache-Aside)

Para reducir la carga en PostgreSQL y mejorar los tiempos de respuesta, hemos implementado una capa de caché utilizando el patrón **Cache-Aside** (o Lazy Loading).

### Funcionamiento

1. **Lectura**: El sistema busca primero el dato en Redis.
    - **Cache Hit**: Si existe, se devuelve inmediatamente (latencia < 5ms).
    - **Cache Miss**: Si no existe, se consulta a PostgreSQL, se guarda el resultado en Redis con un tiempo de vida (TTL) y se devuelve al usuario.
2. **Escritura e Invalida**: Cada vez que se actualiza o borra un dato en PostgreSQL, la entrada correspondiente en Redis es **invalidada** (borrada) para asegurar que el próximo lector obtenga datos frescos.

### Implementación Técnica

Las utilidades de caché se encuentran en `src/shared/utils/cache.utils.ts`.

- **TTL Estándar**: 3600 segundos (1 hora).
- **TTL Colecciones**: 86400 segundos (24 horas), debido a su baja frecuencia de cambio.

## Prisma

Prisma es un ORM moderno que proporciona:

- Type-safety completo con TypeScript
- Migraciones automáticas
- Cliente generado con autocompletado
- Prisma Studio para visualizar datos
- Excelente experiencia de desarrollo

### Archivos Principales

- `prisma/schema.prisma` - Define el esquema de la base de datos
- `generated/prisma/` - Cliente de Prisma generado automáticamente
- `src/prismaClient.ts` - Instancia del cliente de Prisma

## 🔍 Herramientas de Introspección y Administración

Para facilitar el desarrollo y la auditoría de datos, el proyecto cuenta con las siguientes herramientas integradas:

### 🛠️ Prisma Studio
Es nuestro panel de administración visual. Permite explorar las relaciones entre tablas y realizar ediciones rápidas sin escribir SQL.
* **Comando:** `npx prisma studio`
* **Acceso:** `http://localhost:5555`


## 📐 Esquema de Prisma

### Visualización del Diagrama (ERD)
🔗 **[Enlace a dbdiagram.io](https://dbdiagram.io/d/69a867c3a3f0aa31e1d2510d)**

### Definición Técnica (`schema.prisma`)

El archivo `prisma/schema.prisma` define la estructura de la base de datos:

```generator client {
  provider = "prisma-client-js" 
}

datasource db {
  provider = "postgresql"
}

enum User_States {
  DISCONNECTED
  CONNECTED
  UNKNOWN
  IN_GAME
}

enum Friendship_States {
  PENDING
  FRIEND
  BLOCKED
}

enum Rarity {
  COMMON
  UNCOMMON
  SPECIAL
  EPIC
  LEGENDARY
}

model User {
  id_user        Int         @id @default(autoincrement())
  username       String      @unique
  email          String      @unique
  password       String
  coins          Int         @default(0)
  exp_level      Int         @default(0)
  progress_level Int         @default(0)
  state          User_States @default(UNKNOWN)
  personal_state String? // Para añadir 

  my_cards UserCard[]
  my_deck  Deck[]
  games    UserGameStats[]

  friends_sent     Friendships[] @relation("Enviadas")
  friends_received Friendships[] @relation("Recibidas")
}

model UserCard {
  id_user_card Int @id @default(autoincrement())
  id_user      Int
  id_card      Int

  user User @relation(fields: [id_user], references: [id_user])

  // Un UserCard (una carta física del usuario) puede estar en varios mazos
  card       Cards      @relation(fields: [id_card], references: [id_card])
  deck_cards DeckCard[]

  @@index([id_user])
}

model Deck {
  id_deck Int    @id @default(autoincrement())
  name    String @default("Nuevo Mazo")
  id_user Int
  user    User   @relation(fields: [id_user], references: [id_user])

  // Las cartas que componen este mazo específico
  cards DeckCard[]
}

// Tabla intermedia para que una carta de mi inventario esté en un mazo
model DeckCard {
  id_deck      Int
  id_user_card Int

  deck      Deck     @relation(fields: [id_deck], references: [id_deck])
  user_card UserCard @relation(fields: [id_user_card], references: [id_user_card])

  @@id([id_deck, id_user_card])
}

model Cards {
  id_card       Int        @id @default(autoincrement())
  title         String     @unique
  rarity        Rarity     @default(COMMON)
  id_collection Int
  collection    Collection @relation(fields: [id_collection], references: [id_collection])

  // Relación con los inventarios de los usuarios
  owners UserCard[]
}

model Collection {
  id_collection Int     @id @default(autoincrement())
  name          String  @unique
  description   String?
  releaseDate   DateTime @default(now())
  cards         Cards[]
}

model Friendships {
  id_user_1 Int
  id_user_2 Int

  user_1 User @relation("Enviadas", fields: [id_user_1], references: [id_user])
  user_2 User @relation("Recibidas", fields: [id_user_2], references: [id_user])

  state          Friendship_States
  beggining_date DateTime          @default(now())

  @@id([id_user_1, id_user_2])
}

model Games_log {
  id_game        Int      @id @default(autoincrement())
  duration       Int
  beggining_date DateTime @default(now())

  participants UserGameStats[]
}

model UserGameStats {
  points Int // Los puntos de ESTE usuario en ESTA partida
  place  Int // El puesto de ESTE usuario en ESTA partida

  id_user Int
  id_game Int
  user    User      @relation(fields: [id_user], references: [id_user])
  game    Games_log @relation(fields: [id_game], references: [id_game])

  @@id([id_user, id_game]) // Clave primaria compuesta
}
```

### Tipos de Datos Comunes

| Prisma Type | PostgreSQL Type | TypeScript Type |
| ----------- | --------------- | --------------- |
| `String`    | `text`          | `string`        |
| `Int`       | `integer`       | `number`        |
| `Float`     | `double`        | `number`        |
| `Boolean`   | `boolean`       | `boolean`       |
| `DateTime`  | `timestamp`     | `Date`          |
| `Json`      | `jsonb`         | `object`        |

### Atributos de Campo

- `@id` - Campo de clave primaria
- `@unique` - Valor único
- `@default()` - Valor por defecto
- `@updatedAt` - Se actualiza automáticamente
- `@map()` - Nombre diferente en la BD
- `?` - Campo opcional (nullable)

### Relaciones

```prisma
model User {
  id    Int     @id @default(autoincrement())
  posts Post[]  // One-to-Many
}

model Post {
  id       Int    @id @default(autoincrement())
  title    String
  author   User   @relation(fields: [authorId], references: [id])
  authorId Int
}
```

## Flujo de Trabajo con Prisma

### 1. Modificar el Schema

Edita `prisma/schema.prisma` para añadir o modificar modelos.

### 2. Crear una Migración

```bash
npx prisma migrate dev --name nombre_descriptivo
```

Esto:

- Crea un archivo de migración SQL en `prisma/migrations/`
- Aplica la migración a la base de datos
- Regenera el cliente de Prisma

### 3. Aplicar Migraciones en Producción

```bash
npx prisma migrate deploy
```

### 4. Regenerar el Cliente

Si cambias algo en el schema sin crear migración:

```bash
npx prisma generate
```

## Usar el Cliente de Prisma

### Importar el Cliente

```typescript
import { prisma } from '@/prismaClient';
```

### Operaciones CRUD

#### Create (Crear)

```typescript
const user = await prisma.user.create({
  data: {
    email: 'usuario@example.com',
    name: 'Usuario',
  },
});
```

#### Read (Leer)

```typescript
// Obtener todos
const users = await prisma.user.findMany();

// Obtener uno por ID
const user = await prisma.user.findUnique({
  where: { id: 1 },
});

// Buscar con filtros
const users = await prisma.user.findMany({
  where: {
    email: {
      contains: '@example.com',
    },
  },
});

// Con relaciones
const userWithPosts = await prisma.user.findUnique({
  where: { id: 1 },
  include: { posts: true },
});
```

#### Update (Actualizar)

```typescript
const user = await prisma.user.update({
  where: { id: 1 },
  data: {
    name: 'Nuevo Nombre',
  },
});
```

#### Delete (Eliminar)

```typescript
const user = await prisma.user.delete({
  where: { id: 1 },
});

// Eliminar múltiples
await prisma.user.deleteMany({
  where: {
    email: {
      contains: 'spam',
    },
  },
});
```

### Operaciones Avanzadas

#### Transacciones

```typescript
await prisma.$transaction(async (tx) => {
  const user = await tx.user.create({
    data: { email: 'user@example.com' },
  });

  await tx.post.create({
    data: {
      title: 'Mi post',
      authorId: user.id,
    },
  });
});
```

#### Agregaciones

```typescript
const count = await prisma.user.count();

const aggregate = await prisma.user.aggregate({
  _avg: { age: true },
  _min: { age: true },
  _max: { age: true },
});
```

#### Queries en Crudo

```typescript
const users = await prisma.$queryRaw`
  SELECT * FROM "User" WHERE email LIKE ${'%@example.com'}
`;
```

## Prisma Studio

Prisma Studio es una GUI para ver y editar datos:

```bash
npx prisma studio
```

Esto abrirá una interfaz web en `http://localhost:5555` donde podrás:

- Ver todas las tablas y sus datos
- Crear, editar y eliminar registros
- Explorar relaciones
- Ejecutar queries

## Migraciones

### Estructura de una Migración

Las migraciones se guardan en `prisma/migrations/`:

```
prisma/migrations/
├── 20240128000000_init/
│   └── migration.sql
├── 20240128100000_add_user_model/
│   └── migration.sql
└── migration_lock.toml
```

### Comandos de Migración

```bash
# Crear y aplicar migración en desarrollo
npx prisma migrate dev --name descripcion

# Aplicar migraciones pendientes
npx prisma migrate deploy

# Ver estado de migraciones
npx prisma migrate status

# Resetear base de datos (⚠️ elimina datos)
npx prisma migrate reset

# Resolver conflictos
npx prisma migrate resolve --applied "nombre_migracion"
```

### Estrategias de Migración

#### Desarrollo

- Usa `migrate dev` para iterar rápidamente
- Las migraciones se crean y aplican automáticamente
- Puedes resetear cuando sea necesario

#### Producción

- Usa `migrate deploy` en CI/CD
- Nunca uses `migrate reset` en producción
- Haz backup antes de aplicar migraciones

## Conexión a la Base de Datos

### Supabase

Si usas Supabase, obtén la cadena de conexión:

1. Ve a tu proyecto en [Supabase](https://supabase.com)
2. Settings > Database
3. Copia la "Connection string" en modo "Session"
4. Añádela a tu archivo `.env`:

```env
DATABASE_URL="postgresql://postgres:[YOUR-PASSWORD]@db.[YOUR-PROJECT].supabase.co:5432/postgres"
```

### PostgreSQL Local

Si usas PostgreSQL local:

```env
DATABASE_URL="postgresql://usuario:contraseña@localhost:5432/nombre_bd"
```

## Buenas Prácticas

### 1. Nunca Editar Migraciones Aplicadas

Una vez que una migración está en producción, no la modifiques. Crea una nueva migración para cambios adicionales.

### 2. Usa Transacciones para Operaciones Múltiples

```typescript
await prisma.$transaction([
  prisma.user.create({ data: userData }),
  prisma.profile.create({ data: profileData }),
]);
```

### 3. Manejo de Errores

```typescript
try {
  await prisma.user.create({ data: userData });
} catch (error) {
  if (error.code === 'P2002') {
    // Error de violación de restricción única
    throw new Error('El email ya existe');
  }
  throw error;
}
```

### 4. Cierra la Conexión al Terminar

```typescript
process.on('beforeExit', async () => {
  await prisma.$disconnect();
});
```

### 5. Usa Select para Optimizar Queries

```typescript
// Solo selecciona campos necesarios
const users = await prisma.user.findMany({
  select: {
    id: true,
    email: true,
    // Omite campos pesados que no necesitas
  },
});
```

## Solución de Problemas

### Error: "Can't reach database server"

Verifica:

- Que la base de datos esté corriendo
- Que la `DATABASE_URL` sea correcta
- Que no haya firewall bloqueando la conexión

### Error: "Migration failed"

```bash
# Ver el estado
npx prisma migrate status

# Marcar como aplicada si ya lo está manualmente
npx prisma migrate resolve --applied "nombre_migracion"
```

### Regenerar el Cliente

Si los tipos no están actualizados:

```bash
npx prisma generate
```

## Recursos Adicionales

- [Documentación oficial de Prisma](https://www.prisma.io/docs/)
- [Prisma Schema Reference](https://www.prisma.io/docs/orm/reference/prisma-schema-reference)
- [Prisma Client API](https://www.prisma.io/docs/orm/reference/prisma-client-reference)
- [Guía de Migraciones](https://www.prisma.io/docs/orm/prisma-migrate)
- [Supabase Documentation](https://supabase.com/docs)

## Próximos Pasos

- Aprende cómo usar esto en el código: [Desarrollo](03-Desarrollo)
- Entiende la arquitectura: [Arquitectura del Proyecto](04-Arquitectura-del-Proyecto)
