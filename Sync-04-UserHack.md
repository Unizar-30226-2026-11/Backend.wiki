# Crear usuario Keystudios

## Resumen

Este script crea o actualiza el usuario especial de la cuenta de administración de contenido:

- Username: Keystudios
- Email: contact@keystudios.app
- Contraseña: megustaEmbutidosTripleB

Además, deja al usuario con muchas monedas, le asigna todos los tableros existentes y le añade todas las cartas de la base de datos. El objetivo es tener una cuenta lista para pruebas, validación de inventario o depuración del juego.

## Archivo

- Script principal: `src/scripts/create-keystudios.ts`
- Scripts de ejecución: `package.json`

## Qué hace

El script realiza estas acciones:

1. Busca si ya existe un usuario con el email o el nombre de usuario de Keystudios.
2. Si no existe, lo crea usando la misma lógica central del backend para el alta inicial.
3. Si ya existe, lo actualiza para dejarlo en el estado esperado.
4. Después del alta, le asigna las monedas definidas por el script. (Esto no sé por qué no funciona)
5. Le asigna todos los tableros existentes.
6. Le asigna todas las cartas existentes.
7. Crea un mazo base si hace falta para dejar inventario y deck consistentes.
8. Cierra Prisma de forma controlada al terminar.

## Decisión técnica

Se usa Prisma directamente en el script en vez de llamar a la API del backend por HTTP.

Motivos:

- No depende de que el backend esté levantado.
- Evita duplicar lógica de acceso a datos.
- Es más rápido y más robusto para un script administrativo.
- Sigue reutilizando la lógica de hash del alta inicial al crear el usuario.

## Requisitos previos

Antes de ejecutarlo, asegúrate de tener:

- `DATABASE_URL` configurada
- La base de datos accesible
- Las tablas y relaciones ya migradas
- Cartas y tableros ya cargados si quieres que se asignen todos

## Ejecución

### En desarrollo

```bash
npm run create-keystudios:ts
```

### Compilado a JavaScript

Primero compila el proyecto:

```bash
npm run build
```

Después ejecuta el script compilado:

```bash
npm run create-keystudios
```

## Resultado esperado

Al finalizar, la base de datos tendrá un usuario con:

- Username: Keystudios
- Email: contact@keystudios.app
- Contraseña cifrada
- Muchas monedas
- Todos los tableros
- Todas las cartas

## Notas importantes

- El script es idempotente: si lo vuelves a ejecutar, actualiza el usuario y vuelve a dejarlo consistente.
- Si faltan cartas o tableros en la base de datos, el script solo podrá asignar lo que exista.
- Si quieres cambiar el número de monedas, hay que modificar la constante `STARTING_COINS` en el script.

## Mantenimiento

Si en el futuro cambian:

- El esquema de usuarios
- La forma de hashear contraseñas
- La estructura de cartas o tableros

habrá que revisar este script para mantenerlo alineado con el backend.

## Docker Compose

Si ya tienes el servicio `sync` en tu `docker-compose.yml`, puedes reutilizarlo sin definir un servicio nuevo ni descargar otra imagen. Solo tienes que sobrescribir el comando al ejecutar el contenedor:

```bash
docker compose run --rm sync npm run create-keystudios
```

Si prefieres dejarlo en el compose como servicio separado, también puedes definir otro servicio con la misma imagen `backend-tools`, pero no es necesario para este caso.