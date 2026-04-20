# CI/CD: Comprobación de compilación

Archivo: `.github/workflows/compile-check.yml`

> [!NOTE]
> Es necesario que pase este test para mergear a la rama main

## Cuándo se ejecuta

- `push` hacia `main`
- `pull_request` hacia `main`

## Qué valida

Comprueba que el proyecto compila de extremo a extremo antes de permitir cambios en la rama principal.

## Secuencia de ejecución

1. Hace checkout del repositorio.
2. Configura Node.js 20 con caché de `npm`.
3. Instala dependencias con `npm ci`.
4. Ejecuta `npx prisma generate` para preparar los tipos de Prisma.
5. Ejecuta `npm run build`.

## Objetivo

Garantizar que el código TypeScript y la generación de artefactos siguen siendo compatibles y que no hay errores de compilación en la rama protegida.
