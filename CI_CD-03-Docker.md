# CI/CD: Publicación de imagen Docker

Archivo: `.github/workflows/docker-publish.yml`

## Cuándo se ejecuta

- `push` hacia `main`

## Qué hace

Construye y publica la imagen Docker del backend en GHCR (`ghcr.io`).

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

Dejar una imagen lista para despliegue cada vez que se integra código en `main`.
