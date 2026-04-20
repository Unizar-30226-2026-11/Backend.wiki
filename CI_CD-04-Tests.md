# CI/CD: Tests

Este repositorio separa la suite de tests en varios workflows para que GitHub Actions solo ejecute lo necesario según la parte del código que cambia.

## Resumen de workflows de test

| Workflow          | Archivo                                | Qué valida                                                                         |
| ----------------- | -------------------------------------- | ---------------------------------------------------------------------------------- |
| Core Engine Tests | `.github/workflows/tests.game.yml`     | `DixitEngine`, `StandardStrategy`, `StellaStrategy` y su lógica asociada.          |
| Service Tests     | `.github/workflows/tests.services.yml` | Servicios de negocio y su integración con Prisma, Redis y la capa de persistencia. |
| Utility Tests     | `.github/workflows/tests.utils.yml`    | Utilidades compartidas y comportamiento ligado a Redis.                            |
| Socket Tests      | `.github/workflows/tests.sockets.yml`  | Flujo completo de sockets y la interacción con backend, Prisma y Redis.            |
| Worker Tests      | `.github/workflows/tests.workers.yml`  | Workers de BullMQ y su lógica en `src/workers/**`.                                 |

## Reglas comunes

Todos estos workflows siguen la misma base:

- Solo reaccionan ante `push` y `pull_request` sobre `main` y `develop`.
- Usan filtros `paths` para evitar ejecuciones innecesarias.
- Ejecutan en `ubuntu-latest` con Node.js 20.
- Instalan dependencias con `npm ci`.
- Usan `concurrency` para cancelar ejecuciones previas del mismo workflow cuando llega un commit nuevo.

## Tests del motor

Archivo: `.github/workflows/tests.game.yml`

### Cuándo se ejecuta

- Cambios en `src/core/engines/**`
- Cambios en `src/shared/types/**`
- Eventos `push` o `pull_request` hacia `main` o `develop`

### Qué hace

1. Hace checkout del repositorio.
2. Configura Node.js 20 con caché de `npm`.
3. Instala dependencias con `npm ci`.
4. Ejecuta `npx jest engine`.

### Objetivo

Mantener estables las reglas centrales del juego y detectar regresiones en la lógica del motor antes de que lleguen a producción.

## Tests de servicios

Archivo: `.github/workflows/tests.services.yml`

### Cuándo se ejecuta

- Cambios en `src/services/**`
- Cambios en `src/infrastructure/**`
- Cambios en `src/shared/types/**`
- Cambios en `src/shared/constants/**`
- Cambios en `prisma/**`
- Cambios en `package.json`
- Cambios en `prisma.config.ts`

### Qué hace

1. Hace checkout del repositorio.
2. Configura Node.js 20 con caché de `npm`.
3. Instala dependencias con `npm ci`.
4. Levanta PostgreSQL y Redis con Docker.
5. Espera a que PostgreSQL esté listo.
6. Genera Prisma, aplica el esquema y carga seed.
7. Ejecuta `npx jest src/services --runInBand --detectOpenHandles`.

### Objetivo

Validar la lógica de negocio de los servicios con un entorno parecido al real, evitando fallos por integración con base de datos o Redis.

## Tests de utilidades

Archivo: `.github/workflows/tests.utils.yml`

### Cuándo se ejecuta

- Cambios en `src/shared/utils/**`
- Cambios en `src/infrastructure/redis.ts`
- Cambios en `package.json`

### Qué hace

1. Hace checkout del repositorio.
2. Configura Node.js 20 con caché de `npm`.
3. Instala dependencias con `npm ci`.
4. Levanta Redis con Docker.
5. Espera a que Redis responda correctamente.
6. Ejecuta `npx jest src/shared/utils --runInBand`.

### Objetivo

Aislar y comprobar funciones auxiliares y comportamiento compartido que no requiere arrancar toda la aplicación.

## Tests de sockets

Archivo: `.github/workflows/tests.sockets.yml`

### Cuándo se ejecuta

- Cambios en `src/sockets/**`
- Cambios en `src/services/**`
- Cambios en `src/repositories/**`
- Cambios en `src/infrastructure/**`
- Cambios en `src/core/**`
- Cambios en `src/shared/**`
- Cambios en `src/api/middlewares/**`
- Cambios en `src/sockets/middleware/**`
- Cambios en `src/workers/**`
- Cambios en `src/index.ts`
- Cambios en `src/app.ts`
- Cambios en `prisma/**`
- Cambios en `package.json`
- Cambios en `prisma.config.ts`

### Qué hace

1. Hace checkout del repositorio.
2. Configura Node.js 20 con caché de `npm`.
3. Instala dependencias con `npm ci`.
4. Levanta PostgreSQL y Redis.
5. Espera a que ambos servicios estén listos.
6. Genera Prisma, aplica el esquema y carga seed.
7. Arranca el backend con `npm run dev`.
8. Espera a que la documentación Swagger responda en `/api-docs`.
9. Ejecuta `npx jest src/sockets/__tests__/full-flow.socket.test.ts --detectOpenHandles`.

### Objetivo

Probar el flujo completo de comunicación por sockets con infraestructura real de apoyo.

## Tests de workers

Archivo: `.github/workflows/tests.workers.yml`

### Cuándo se ejecuta

- Cambios en `src/workers/**`
- Cambios en `src/services/**`
- Cambios en `src/repositories/**`
- Cambios en `src/infrastructure/**`
- Cambios en `src/shared/**`
- Cambios en `package.json`

### Qué hace

1. Hace checkout del repositorio.
2. Configura Node.js 20 con caché de `npm`.
3. Instala dependencias con `npm ci`.
4. Ejecuta `npx jest src/workers --runInBand --detectOpenHandles`.

### Objetivo

Verificar la lógica de los workers de BullMQ y evitar regresiones en tareas asíncronas o encoladas.
