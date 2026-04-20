# Guía de Desarrollo

Esta guía proporciona información útil para desarrolladores que trabajen en el proyecto Backend.

## Flujo de Trabajo de Desarrollo

### 1. Configuración Inicial

Asegúrate de haber seguido la [Guía de Instalación](02-Instalación-y-Configuración).

### 2. Crear una Rama

Antes de comenzar a trabajar en una nueva funcionalidad o corrección:

```bash
git checkout main
git pull origin main
git checkout -b feature/nombre-de-la-funcionalidad
```

Convención de nombres de ramas:

- `feature/descripcion` - Para nuevas funcionalidades
- `fix/descripcion` - Para correcciones de bugs
- `refactor/descripcion` - Para refactorizaciones
- `docs/descripcion` - Para cambios en documentación

### 3. Desarrollo

#### Ejecutar en Modo Desarrollo

```bash
npm run dev
```

Esto iniciará el servidor con hot-reload, por lo que los cambios se reflejarán automáticamente.

#### Mantener el Código Limpio

Antes de hacer commit, ejecuta:

```bash
# Verificar el código con ESLint
npm run lint

# Formatear el código con Prettier
npm run format
```

### 4. Testing

```bash
# Ejecutar tests (cuando estén implementados)
npm test
```

### 5. Commit y Push

```bash
git add .
git commit -m "feat: descripción del cambio"
git push origin nombre-de-tu-rama
```

Convención de mensajes de commit (Conventional Commits):

- `feat:` - Nueva funcionalidad
- `fix:` - Corrección de bug
- `refactor:` - Refactorización de código
- `docs:` - Cambios en documentación
- `style:` - Cambios de formato (no afectan el código)
- `test:` - Añadir o modificar tests
- `chore:` - Cambios en herramientas o configuración

### 6. Pull Request

Crea un Pull Request en GitHub desde tu rama hacia `main`.

## Añadir una Nueva Funcionalidad

### Ejemplo: Crear un Endpoint para Usuarios

#### 1. Definir el Modelo en Prisma

Edita `prisma/schema.prisma`:

```prisma
model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

Luego ejecuta:

```bash
npx prisma migrate dev --name add_user_model
npx prisma generate
```

#### 2. Crear el Servicio

Crea `src/services/userService.ts`:

```typescript
import { prisma } from '@/prismaClient';

export const getAllUsers = async () => {
  return await prisma.user.findMany();
};

export const getUserById = async (id: number) => {
  return await prisma.user.findUnique({
    where: { id },
  });
};

export const createUser = async (data: { email: string; name?: string }) => {
  return await prisma.user.create({ data });
};

export const updateUser = async (
  id: number,
  data: { email?: string; name?: string },
) => {
  return await prisma.user.update({
    where: { id },
    data,
  });
};

export const deleteUser = async (id: number) => {
  return await prisma.user.delete({
    where: { id },
  });
};
```

Exporta el servicio en `src/services/index.ts`:

```typescript
export * as userService from './userService';
```

#### 3. Crear el Controlador

Crea `src/controllers/userController.ts`:

```typescript
import { Request, Response } from 'express';
import { userService } from '@/services';

export const getUsers = async (req: Request, res: Response) => {
  try {
    const users = await userService.getAllUsers();
    res.json(users);
  } catch (error) {
    res.status(500).json({ error: 'Error al obtener usuarios' });
  }
};

export const getUser = async (req: Request, res: Response) => {
  try {
    const id = parseInt(req.params.id);
    const user = await userService.getUserById(id);

    if (!user) {
      return res.status(404).json({ error: 'Usuario no encontrado' });
    }

    res.json(user);
  } catch (error) {
    res.status(500).json({ error: 'Error al obtener usuario' });
  }
};

export const createUser = async (req: Request, res: Response) => {
  try {
    const user = await userService.createUser(req.body);
    res.status(201).json(user);
  } catch (error) {
    res.status(500).json({ error: 'Error al crear usuario' });
  }
};

export const updateUser = async (req: Request, res: Response) => {
  try {
    const id = parseInt(req.params.id);
    const user = await userService.updateUser(id, req.body);
    res.json(user);
  } catch (error) {
    res.status(500).json({ error: 'Error al actualizar usuario' });
  }
};

export const deleteUser = async (req: Request, res: Response) => {
  try {
    const id = parseInt(req.params.id);
    await userService.deleteUser(id);
    res.status(204).send();
  } catch (error) {
    res.status(500).json({ error: 'Error al eliminar usuario' });
  }
};
```

Exporta el controlador en `src/controllers/index.ts`:

```typescript
export * as userController from './userController';
```

#### 4. Crear las Rutas

Crea `src/routes/userRoutes.ts`:

```typescript
import { Router } from 'express';
import { userController } from '@/controllers';

const router = Router();

router.get('/users', userController.getUsers);
router.get('/users/:id', userController.getUser);
router.post('/users', userController.createUser);
router.put('/users/:id', userController.updateUser);
router.delete('/users/:id', userController.deleteUser);

export default router;
```

#### 5. Registrar las Rutas en la App

En `src/routes/index.ts`:

```typescript
import { Express } from 'express';
import userRoutes from './userRoutes';

export const setupRoutes = (app: Express) => {
  app.use('/api', userRoutes);
  // Otras rutas...
};
```

## Trabajar con la Base de Datos

### Crear una Migración

Después de modificar `schema.prisma`:

```bash
npx prisma migrate dev --name descripcion_del_cambio
```

### Ver los Datos en Prisma Studio

```bash
npx prisma studio
```

Esto abrirá una interfaz visual en el navegador para ver y editar datos.

### Resetear la Base de Datos

⚠️ **CUIDADO**: Esto eliminará todos los datos.

```bash
npx prisma migrate reset
```

## Estructura de Código Recomendada

### Organización de Imports

```typescript
// 1. Imports de Node.js / librerías externas
import { Request, Response } from 'express';

// 2. Imports de la aplicación
import { prisma } from '@/prismaClient';
import { userService } from '@/services';

// 3. Imports de tipos
import type { User } from '@prisma/client';
```

### Uso de TypeScript

Aprovecha al máximo TypeScript:

```typescript
// Define tipos para los datos
interface CreateUserDto {
  email: string;
  name?: string;
}

// Usa los tipos generados por Prisma
import { User } from '@prisma/client';

// Usa tipos genéricos
const getItems = async <T>(model: string): Promise<T[]> => {
  // ...
};
```

## Herramientas de Desarrollo

### VSCode Extensions Recomendadas

- ESLint
- Prettier
- Prisma
- TypeScript
- Docker (si usas Docker)

### Configuración de VSCode

Crea `.vscode/settings.json`:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  }
}
```

## Solución de Problemas Comunes

### Hot Reload no funciona

Reinicia el servidor de desarrollo:

```bash
npm run dev
```

### Errores de tipos después de cambiar el schema

Regenera el cliente de Prisma:

```bash
npx prisma generate
```

### Conflictos de migración

Si hay conflictos en las migraciones:

```bash
npx prisma migrate resolve --applied NOMBRE_MIGRACION
```

## Recursos Adicionales

- [Documentación de Express](https://expressjs.com/)
- [Documentación de Prisma](https://www.prisma.io/docs/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)

## Integración Continua (CI/CD)

Nuestro proyecto incluye validación automática mediante **GitHub Actions**. Cuando hagas push de tus cambios o crees un Pull Request:

- Se ejecutan automáticamente los tests del motor del juego
- Se valida la calidad del código
- Los cambios en `src/core/engines/**` y `src/shared/types/**` activan los tests del motor
- Solo se permite hacer merge si todos los tests pasan ✅

Para conocer más detalles sobre el flujo de CI/CD, consulta la documentación sobre [GitHub Actions](CI_CD-05-Tests).

## Próximos Pasos

- Consulta la [Arquitectura del Proyecto](04-Arquitectura-del-Proyecto) para entender mejor la estructura
- Lee sobre [Base de Datos](05-Base-de-Datos) para trabajar con Prisma
- Revisa la [Documentación de CI/CD](CI_CD-05-Tests) para entender el flujo automatizado
