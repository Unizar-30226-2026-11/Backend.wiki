## Navegación del sistema de sync

- Sync General
- Sync de Cartas
- Sync de Tableros

## Objetivo

El sistema de sync generalizado permite ejecutar todos los scripts de sincronización del proyecto en una sola orden.

Funciona en dos escenarios:

- Desarrollo (TypeScript): ejecuta scripts en src/scripts
- Producción compilada (JavaScript): ejecuta scripts en dist/scripts

El orquestador está en sync.ts y detecta automáticamente todos los archivos con prefijo sync-.

## Scripts npm

Definidos en package.json:

```json
"sync": "ts-node-dev --transpile-only src/scripts/sync.ts",
"sync:prod": "node dist/scripts/sync.js"
```

### Uso recomendado

- Local/desarrollo: npm run sync
- Docker/compilado: npm run build && npm run sync:prod

## Descubrimiento automático de scripts

El orquestador:

1. Lista archivos del mismo directorio donde se ejecuta (src/scripts o dist/scripts).
2. Filtra por nombre que empieza por sync-.
3. Ignora el propio sync.ts o sync.js.
4. Filtra por extensión según runtime actual:
   - .ts si ejecutas npm run sync
   - .js si ejecutas npm run sync:prod
5. Ordena alfabéticamente y ejecuta en serie.

Esto significa que si añades un nuevo script, por ejemplo:

- src/scripts/sync-users.ts

no hay que tocar el orquestador: se ejecutará automáticamente.

## Modos de ejecución

### Modo interactivo

Si hay terminal interactiva (TTY), el sistema pregunta por cada script detectado:

- Si quieres ejecutarlo o saltarlo.
- Qué carpeta usar para ese script.
- Si activar cleanup para ese script.

Ventaja: puedes usar carpetas diferentes para cada tipo de sync en una misma ejecución.

### Modo no interactivo

Si no hay TTY (por ejemplo en CI o algunos contenedores), no hace preguntas.

Aplica los argumentos de línea de comandos a todos los scripts.

También puedes forzar comportamiento:

- Forzar interactivo: --interactive
- Forzar no interactivo: --no-interactive

Importante: no se pueden usar ambos flags a la vez.

## Rutas y expansión de home

El orquestador normaliza rutas que empiezan por ~ para evitar errores de concatenación con el directorio de trabajo:

- ~ -> home del usuario
- ~/carpeta -> ruta absoluta dentro de home

Ejemplo válido:

- ~/Téléchargements/Tableros

## Paso de argumentos a cada sync

En modo interactivo, cada script recibe sus propios argumentos según lo respondido:

- carpeta opcional
- --cleanup opcional

En modo no interactivo, el orquestador interpreta una carpeta base común y deriva la carpeta concreta de cada subscript:

- Base por defecto: /app/sync-data
- Puede sobreescribirse con un argumento posicional o con --base-dir
- Cada script recibe la subcarpeta correspondiente, por ejemplo:
  - /app/sync-data/Cards
  - /app/sync-data/Boards

Los argumentos restantes, como --cleanup, se aplican a todos los scripts.

## Compatibilidad con Docker (código compilado)

Para imágenes con TypeScript ya compilado:

1. Ejecutar build para generar dist
2. Ejecutar sync:prod

Comando típico:

```bash
npm run build && npm run sync:prod
```

El orquestador compilado usa node y ejecuta los sync-*.js en dist/scripts.

## Ejemplos de uso

### 1) Desarrollo interactivo

```bash
npm run sync
```

### 2) Desarrollo no interactivo

```bash
npm run sync -- --no-interactive /ruta/global --cleanup
```

### 3) Producción compilada (Docker)

```bash
npm run sync:prod -- --no-interactive /ruta/global
```

## Convención para nuevos sync scripts

Para que un script entre en la ejecución automática:

- Debe vivir en src/scripts.
- Debe llamarse sync-<algo>.ts.
- Debe aceptar argumentos por process.argv, al menos carpeta y/o flags.

Tras compilar, su equivalente en dist/scripts será detectado por sync:prod.

## Manejo de errores

- Si falla un sync concreto, el orquestador corta la ejecución y devuelve error.
- Si no hay scripts detectados, informa y termina sin error.
- Si no se selecciona ningún script en modo interactivo, informa y termina sin error.

## Referencias

- Orquestador TS: sync.ts
- Entrada prod compilada: sync.js
- Scripts npm: package.json