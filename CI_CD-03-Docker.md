# CI/CD: Publicación de imagen Docker

Archivo: `.github/workflows/docker-publish.yml`

## Cuándo se ejecuta

- `push` hacia `main`

## Qué hace

Construye y publica en GHCR (`ghcr.io`) dos imágenes desde el mismo `Dockerfile`:

- `runtime`: imagen principal del backend lista para despliegue.
- `tools`: imagen auxiliar para tareas de mantenimiento como migraciones y sincronizaciones.

## Permisos necesarios

El workflow usa estos permisos sobre `GITHUB_TOKEN`:

- `contents: read`
- `packages: write`

## Secuencia de ejecución

1. Hace checkout del repositorio.
2. Normaliza el nombre de la imagen a minúsculas.
3. Inicia sesión en GitHub Container Registry.
4. Construye la imagen con `docker/build-push-action`.
5. Publica dos tags:
   - `latest`
   - el hash del commit (`${{ github.sha }}`)

## Objetivo

Dejar disponibles, después de cada integración en `main`, una imagen del backend para ejecución normal y otra imagen de herramientas para operaciones administrativas.
