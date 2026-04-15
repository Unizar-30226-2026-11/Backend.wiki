# Sync Boards

## Navegación del sistema de sync

- [Sync General](Sync-01-General)
- [Sync de Cartas](Sync-02-Cartas)
- [Sync de Tableros](Sync-03-Tableros)

## Objetivo

Sincronizar imagenes de tableros entre una carpeta local y dos destinos:

- Base de datos Prisma (tabla Board)
- Supabase Storage (bucket game-assets, carpeta boards)

El script esta implementado en [src/scripts/sync-boards.ts](src/scripts/sync-boards.ts).

## Comando

El proyecto expone este script en [package.json](package.json):

```json
"sync:boards": "ts-node-dev --transpile-only src/scripts/sync-boards.ts"
```

Ejecucion basica:

```bash
npm run sync:boards
```

Ejecucion indicando carpeta de entrada:

```bash
npm run sync:boards -- /ruta/a/Tableros
```

Ejecucion con limpieza:

```bash
npm run sync:boards -- /ruta/a/Tableros --cleanup
```

Tambien acepta alias de limpieza:

- -c
- cleanup

## Variables de entorno requeridas

- DATABASE_URL
- SUPABASE_URL
- SUPABASE_SERVICE_ROLE_KEY

Si falta alguna, el script termina con error.

## Estructura de carpeta de entrada

A diferencia de sync-cards, este script espera una carpeta plana (sin subcarpetas obligatorias):

```text
Tableros/
  classic.png
  neon.webp
  stellar_galaxy.jpg
```

Extensiones soportadas:

- .png
- .webp
- .jpg
- .jpeg

## Comportamiento de sincronizacion

1. Verifica si existe el bucket game-assets.
2. Si no existe, lo crea como publico.
3. Fuerza la configuracion del bucket:
   - public: true
   - mime types permitidos: image/png, image/webp, image/jpeg
   - limite: 10 MB por archivo
4. Recorre todos los archivos validos de la carpeta de entrada.
5. Sube cada archivo a Storage en la ruta:
   - boards/<nombre-archivo-sanitizado>
6. Obtiene la URL publica del archivo.
7. Hace upsert en Board usando name como clave unica.

## Como se calcula el nombre del tablero (Board.name)

El nombre del archivo se transforma asi:

1. Se quitan tildes y caracteres no permitidos.
2. Se sustituyen separadores por guion bajo.
3. Se convierte a mayusculas.

Ejemplos:

- classic.png -> CLASSIC
- stellar-galaxy.webp -> STELLAR_GALAXY
- tablero neon.jpg -> TABLERO_NEON

## Metadatos por defecto

Si el nombre resultante coincide con estos tableros, se usan metadatos especificos:

- CLASSIC:
  - description: El tablero original de madera y estrellas.
  - price: 0
- NEON:
  - description: Un estilo futurista con luces vibrantes y efectos ciberpunk.
  - price: 2000
- STELLAR_GALAXY:
  - description: Viaja a traves del cosmos con este tablero espacial.
  - price: 2000

Para cualquier otro nombre:

- description: Tablero <nombre legible>
- price: 2000

Sin embargo, si el nombre termina por `-<numero>`, el precio será el indicado por ese número.

## Estrategia de subida a Storage

La subida se hace con upsert=false.

Si el archivo ya existe en Storage:

- Se ignora el error de conflicto.
- Se reutiliza la URL publica para el upsert en DB.

Esto permite relanzar el script sin romper por archivos ya subidos.

## Modo cleanup

Si activas cleanup, el script elimina:

- En DB: boards cuyo name no aparece en los archivos procesados
- En Storage: archivos de boards que ya no estan en local

Importante:

- Si existen relaciones activas (por ejemplo UserBoard o PurchaseHistory apuntando a un tablero), la eliminacion en DB puede fallar por claves foraneas.
- Usa cleanup solo cuando tengas claro que los tableros obsoletos no estan referenciados.

## Salida por consola

Al final imprime un resumen con:

- Tableros nuevos
- Tableros actualizados
- Archivos omitidos
- Tableros eliminados (solo con cleanup)
- Archivos eliminados de Storage (solo con cleanup)

## Errores frecuentes y solucion

1. Error por variables de entorno

- Revisa DATABASE_URL, SUPABASE_URL y SUPABASE_SERVICE_ROLE_KEY.

2. Error de acceso a carpeta local

- Verifica que la ruta exista y tenga permisos de lectura.

3. Error al crear o actualizar bucket

- Revisa permisos del service role key.

4. Error en cleanup al borrar Board

- Revisa referencias activas a ese tablero en UserBoard, PurchaseHistory o campos relacionados.

## Recomendaciones de uso

- Haz una ejecucion sin cleanup primero para validar nombres y metadatos.
- Usa nombres de archivo estables para no crear renombrados involuntarios en Board.name.
- Si cambias el nombre de un archivo, se considera un tablero distinto.

## Referencias de codigo

- Script: [src/scripts/sync-boards.ts](src/scripts/sync-boards.ts)
- Script npm: [package.json](package.json#L10)
- Modelo Prisma Board: [prisma/schema.prisma](prisma/schema.prisma#L73)
