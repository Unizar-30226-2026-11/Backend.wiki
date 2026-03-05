# Base de Datos

Este proyecto utiliza **PostgreSQL** como base de datos y **Prisma** como ORM (Object-Relational Mapping).

## Prisma

Prisma es un ORM moderno que proporciona:

- Type-safety completo con TypeScript
- Migraciones automáticas
- Cliente generado con autocompletado
- Prisma Studio para visualizar datos
- Excelente experiencia de desarrollo

Enlace al un esquema de la base de datos relacional en dbdiagram.io: https://dbdiagram.io/d/69a867c3a3f0aa31e1d2510d

### Archivos Principales

- `prisma/schema.prisma` - Define el esquema de la base de datos
- `generated/prisma/` - Cliente de Prisma generado automáticamente
- `src/prismaClient.ts` - Instancia del cliente de Prisma

## Esquema de Prisma

El archivo `prisma/schema.prisma` define la estructura de la base de datos:

```prisma
generator client {
  provider = "prisma-client"
  output   = "../generated/prisma"
}

datasource db {
  provider = "postgresql"
}

// Ejemplo de modelo
model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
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
