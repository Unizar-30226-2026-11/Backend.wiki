# CI/CD: Validación de `npm run dev`

Archivo: `.github/workflows/develop-dev-smoke.yml`

> [!NOTE]
> Es necesario que pase este test para mergear a la rama develop

## Cuándo se ejecuta

Este workflow solo se ejecuta en la rama `develop`:

- `push` sobre `develop`
- `pull_request` hacia `develop`

## Qué valida

Comprueba que el proyecto puede arrancar en modo desarrollo sin errores inmediatos y que el backend levanta correctamente sus servicios principales.

## Entorno

- `ubuntu-latest`
- Node.js 20
- Caché de `npm`
- PostgreSQL + Redis mediante Docker

## Secuencia de ejecución

1. Hace checkout del repositorio.
2. Configura Node.js 20.
3. Instala dependencias con `npm ci`.
4. Levanta PostgreSQL y Redis.
5. Espera a que PostgreSQL y Redis estén operativos.
6. Ejecuta `npx prisma generate` y `npx prisma db push`.
7. Arranca `npm run dev`.
8. Verifica que el proceso siga vivo y que aparezca el mensaje esperado de arranque.
9. Apaga los contenedores con `docker compose down -v`.

## Objetivo

Detectar fallos de arranque antes de que lleguen a la rama `develop`, que es donde se integran cambios de forma continua durante el desarrollo.
