# Sistema de Sync Generalizado

## Navegación del sistema de sync

- [Sync General](Sync-01-General)
- [Sync de Cartas](Sync-02-Cartas)
- [Sync de Tableros](Sync-03-Tableros)

## Objetivo

El sistema de sync generalizado permite ejecutar todos los scripts de sincronizacion del proyecto en una sola orden.

Funciona en dos escenarios:

- Desarrollo (TypeScript): ejecuta scripts en src/scripts
- Produccion compilada (JavaScript): ejecuta scripts en dist/scripts

El orquestador esta en src/scripts/sync.ts y detecta automaticamente todos los archivos con prefijo sync-.

## Scripts npm

Definidos en package.json:

```json
"sync": "ts-node-dev --transpile-only src/scripts/sync.ts",
"sync:prod": "node dist/scripts/sync.js"
```

### Uso recomendado

- Local/desarrollo: npm run sync
- Docker/compilado: npm run build && npm run sync:prod

## Descubrimiento automatico de scripts

El orquestador:

1. Lista archivos del mismo directorio donde se ejecuta (src/scripts o dist/scripts).
2. Filtra por nombre que empieza por sync-.
3. Ignora el propio sync.ts o sync.js.
4. Filtra por extension segun runtime actual:
   - .ts si ejecutas npm run sync
   - .js si ejecutas npm run sync:prod
5. Ordena alfabeticamente y ejecuta en serie.

Esto significa que si anades un nuevo script, por ejemplo:

- src/scripts/sync-users.ts

no hay que tocar el orquestador: se ejecutara automaticamente.

## Modos de ejecucion

### Modo interactivo

Si hay terminal interactiva (TTY), el sistema pregunta por cada script detectado:

- Si quieres ejecutarlo o saltarlo.
- Que carpeta usar para ese script.
- Si activar cleanup para ese script.

Ventaja: puedes usar carpetas diferentes para cada tipo de sync en una misma ejecucion.

### Modo no interactivo

Si no hay TTY (por ejemplo en CI o algunos contenedores), no hace preguntas.
Aplica los argumentos de linea de comandos a todos los scripts.

Tambien puedes forzar comportamiento:

- Forzar interactivo: --interactive
- Forzar no interactivo: --no-interactive

Importante: no se pueden usar ambos flags a la vez.

## Rutas y expansion de home

El orquestador normaliza rutas que empiezan por ~ para evitar errores de concatenacion con el directorio de trabajo:

- ~ -> home del usuario
- ~/carpeta -> ruta absoluta dentro de home

Ejemplo valido:

- ~/Téléchargements/Tableros

## Paso de argumentos a cada sync

En modo interactivo, cada script recibe sus propios argumentos segun lo respondido:

- carpeta opcional
- --cleanup opcional

En modo no interactivo, todos reciben el mismo conjunto de argumentos.

## Compatibilidad con Docker (codigo compilado)

Para imagenes con TypeScript ya compilado:

1. Ejecutar build para generar dist
2. Ejecutar sync:prod

Comando tipico:

```bash
npm run build && npm run sync:prod
```

El orquestador compilado usa node y ejecuta los sync-\*.js en dist/scripts.

## Ejemplos de uso

### 1) Desarrollo interactivo

```bash
npm run sync
```

### 2) Desarrollo no interactivo

```bash
npm run sync -- --no-interactive /ruta/global --cleanup
```

### 3) Produccion compilada (docker)

```bash
npm run sync:prod -- --no-interactive /ruta/global
```

## Convencion para nuevos sync scripts

Para que un script entre en la ejecucion automatica:

- Debe vivir en src/scripts.
- Debe llamarse sync-<algo>.ts.
- Debe aceptar argumentos por process.argv (al menos carpeta y/o flags).

Tras compilar, su equivalente en dist/scripts sera detectado por sync:prod.

## Manejo de errores

- Si falla un sync concreto, el orquestador corta la ejecucion y devuelve error.
- Si no hay scripts detectados, informa y termina sin error.
- Si no se selecciona ningun script en modo interactivo, informa y termina sin error.

## Referencias

- Orquestador TS: src/scripts/sync.ts
- Entrada prod compilada: dist/scripts/sync.js
- Scripts npm: package.json
