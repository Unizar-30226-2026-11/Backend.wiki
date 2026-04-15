# Sync de Cartas y Assets

## Navegación del sistema de sync

- [Sync General](Sync-01-General)
- [Sync de Cartas](Sync-02-Cartas)
- [Sync de Tableros](Sync-03-Tableros)

Esta guía describe el script que recorre un directorio local de imágenes, infiere metadatos de cartas, sube assets al bucket `game-assets` y sincroniza la base de datos.

## Descripción General

El script:

- Recorre imágenes locales `.png`.
- Infiere `rareza`, `colección` y `tema` desde carpetas y nombre de fichero.
- Sube los archivos al bucket `game-assets` de Supabase Storage.
- Crea o actualiza registros en base de datos.
- Opcionalmente limpia datos remotos que ya no existen en local (`--cleanup`).

## Estructura de Carpetas Obligatoria

Las cartas tienen que estar en esta disposición:

`Cartas -> Colección -> Tema -> CartaNombre`

Cada disposición es un directorio, hasta llegar a la carta.

Formato esperado con extensión:

`[Directorio raíz]/[Colección]/[Tema]/[Nombre_Carta]_[rareza].png`

Ejemplo:

`./Cartas/Set-Base/Dragones/Dragon_Rojo_legendary.png`

## Requisitos Previos

Configura estas variables en `.env`:

- `DATABASE_URL`: conexión PostgreSQL.
- `SUPABASE_URL`: URL del proyecto Supabase.
- `SUPABASE_SERVICE_ROLE_KEY`: clave de servicio con permisos de escritura en Storage.

## Uso

Ejecución estándar (sube y actualiza):

```bash
node dist/sync-cards.js ./Ruta/A/Mis/Cartas
```

Ejecución con limpieza bidireccional:

```bash
node dist/sync-cards.js ./Ruta/A/Mis/Cartas --cleanup
```

Argumentos:

1. Ruta (opcional): directorio a escanear. Por defecto, `./Cartas`.
2. `--cleanup` o `-c`: elimina en DB y Storage lo que no exista en la carpeta local procesada.

## Lógica de Procesamiento

### 1. Inferencia de Rareza

Tokens detectados en el nombre de archivo (case-insensitive):

| Token | Rarity (Prisma Enum) |
| :--- | :--- |
| `legendary` | `LEGENDARY` |
| `epic` | `EPIC` |
| `special` | `SPECIAL` |
| `uncommon` / `rare` | `UNCOMMON` |
| Cualquier otro | `COMMON` |

### 2. Formateo de Título

El título en DB se forma como:

`Tema - Nombre de carta limpio`

Ejemplo:

- Archivo: `fuego_eterno_legendary.png`
- Tema: `Magia`
- Título final: `Magia - Fuego Eterno`

### 3. Sanitización de Storage

Para evitar errores de URL:

- Elimina acentos y diacríticos.
- Sustituye espacios y caracteres no alfanuméricos por `-`.
- Convierte a minúsculas los segmentos de carpeta en storage.

### 4. Gestión de Bucket

El script puede crear o actualizar automáticamente la configuración del bucket en Supabase.

## Impacto en Base de Datos (Prisma)

Modelos implicados:

1. `Collection`
   - Busca por `name`.
   - Si no existe, crea la colección antes de procesar sus cartas.
2. `Cards`
   - Usa `upsert` por `title`.
   - Si existe, actualiza `url_image`, `rarity` e `id_collection`.

## Consideraciones de Seguridad

- La `SUPABASE_SERVICE_ROLE_KEY` bypasshea RLS: usar solo en backend o scripts de administración.
- No ejecutar este script en cliente (browser).
- Límite de tamaño: 10 MB.
- Mime types permitidos: `image/png`, `image/webp`, `image/jpeg`.

## Resumen de Salida

Al finalizar, el script informa en consola:

- Colecciones nuevas creadas.
- Cartas creadas vs actualizadas.
- Archivos omitidos por formato incorrecto.
- Si hay `--cleanup`, total de registros y ficheros eliminados.
