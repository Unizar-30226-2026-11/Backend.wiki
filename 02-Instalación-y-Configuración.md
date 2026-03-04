# Instalación y Configuración

Esta guía te ayudará a configurar el entorno de desarrollo para el proyecto Backend.

## Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

- **Node.js** (versión 18 o superior)
- **npm** (viene con Node.js)
- **Git**
- **Docker** (opcional, para contenedorización)
- **PostgreSQL** o acceso a Supabase

## Instalación

### 1. Clonar el Repositorio

```bash
git clone https://github.com/Unizar-30226-2026-11/Backend.git
cd Backend
```

### 2. Instalar Dependencias

```bash
npm install
```

Esto instalará todas las dependencias necesarias:

- Express para el servidor web
- Prisma para la gestión de base de datos
- TypeScript para el desarrollo
- ESLint y Prettier para mantener la calidad del código

### 3. Configurar Variables de Entorno

Crea un archivo `.env` en la raíz del proyecto:

```bash
touch .env
```

Agrega las siguientes variables de entorno (ajusta según tu configuración):

```env
# Puerto del servidor
PORT=3000

# URL de la base de datos
DATABASE_URL="postgresql://usuario:contraseña@localhost:5432/nombre_bd"

# Entorno
NODE_ENV=development
```

> **Nota**: Si usas Supabase, puedes obtener la `DATABASE_URL` desde el panel de Supabase en Settings > Database.

### 4. Configurar la Base de Datos

#### Generar el cliente de Prisma

```bash
npx prisma generate
```

#### Ejecutar las migraciones

```bash
npx prisma migrate dev
```

#### (Opcional) Poblar la base de datos

Si tienes un archivo seed:

```bash
npx prisma db seed
```

## Ejecutar el Proyecto

### Modo Desarrollo

```bash
npm run dev
```

Esto iniciará el servidor en modo desarrollo con hot-reload. El servidor estará disponible en `http://localhost:3000`.

### Modo Producción

```bash
# Compilar el proyecto
npm run build

# Ejecutar el proyecto compilado
node dist/index.js
```

## Usando Docker

Si prefieres usar Docker:

```bash
# Construir la imagen
docker build -t backend .

# Ejecutar el contenedor
docker run -p 3000:3000 --env-file .env backend
```

## Verificar la Instalación

Una vez que el servidor esté corriendo, puedes verificar que todo funciona correctamente:

```bash
curl http://localhost:3000
```

## Solución de Problemas

### Error: "Cannot find module"

Asegúrate de haber ejecutado `npm install` y que todas las dependencias estén instaladas.

### Error de conexión a la base de datos

Verifica que:

- La `DATABASE_URL` en el archivo `.env` sea correcta
- La base de datos esté corriendo y accesible
- El usuario tenga los permisos necesarios

### Errores de TypeScript

Ejecuta el linter para identificar problemas:

```bash
npm run lint
```

## Próximos Pasos

- Lee sobre la [Arquitectura del Proyecto](04-Arquitectura-del-Proyecto)
- Consulta la guía de [Desarrollo](03-Desarrollo)