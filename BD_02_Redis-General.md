# 🔴 1.2 Redis y Redis-OM (Capa de Tiempo Real)

Mientras que PostgreSQL maneja la persistencia a largo plazo, **Redis es el motor que da vida a las partidas en tiempo real**. Lo utilizamos como nuestra base de datos principal (System of Record) para los estados volátiles, emparejamiento (matchmaking) y almacenamiento efímero.

Para facilitar la interacción con Redis y dotarlo de un tipado seguro en TypeScript, utilizamos la librería **Redis-OM**.

---

## 🏗️ Redis-OM y Estructuras JSON

En lugar de guardar simples pares clave-valor, Redis-OM nos permite definir **Esquemas (Schemas)** y almacenar objetos complejos utilizando la estructura nativa /JSON/ de Redis. Esto nos permite realizar búsquedas avanzadas (como buscar lobbies públicos) casi como si fuera una base de datos tradicional.

Nuestra implementación se divide en 4 dominios principales, cada uno con su Esquema (schema.ts) y su Repositorio (repository.ts):

### 1. Lobbies (lobby.schema.ts)
Gestiona las salas de espera. 
* **Uso clave:** Permite buscar salas abiertas mediante el motor de búsqueda de Redis-OM.
* **Ejemplo:** lobbyRepository.search().where('isPrivate').equals(false).return.all()

### 2. Estado de la Partida (game.schema.ts)
El corazón del juego. Almacena la puntuación, las manos de los jugadores, el mazo central y la fase actual.
* **Uso clave:** Se actualiza constantemente con cada acción (jugar carta, votar, etc.). Al terminar, se destruye y se guardan las estadísticas finales en PostgreSQL.

### 3. Tienda Diaria (shop.schema.ts)
Almacenamiento efímero. Guarda el "escaparate" generado aleatoriamente para cada usuario.
* **Uso clave:** Utiliza la función expire(ttl) de Redis para autodestruirse exactamente a la medianoche UTC.

### 4. Sesiones de Usuario (user-session.schema.ts)
Un mapa rápido para saber en qué sala se encuentra un jugador actualmente.
* **Uso clave:** Si un usuario pierde la conexión por un microcorte y vuelve a entrar, el servidor consulta esta tabla para reconectarlo inmediatamente a su lobbyCode activo.

---

## 💧 Patrón de Hidratación / Deshidratación

Redis-OM es potente, pero tiene limitaciones con estructuras de datos dinámicas muy anidadas, como los diccionarios de TypeScript (Record<string, number>) que usamos para las puntuaciones o las manos de los jugadores.

Para evitar errores de validación, hemos implementado un patrón de **Serialización Segura** en la capa de los Repositorios (ej. GameRedisRepository):

1. **Deshidratación (Guardar):** Antes de enviar el objeto a Redis, convertimos los campos complejos a un string utilizando JSON.stringify().
2. **Hidratación (Leer):** Al recuperar el objeto de Redis, aplicamos JSON.parse() con verificaciones de seguridad (fallbacks) para devolver el estado original al motor del juego.

```typescript
// Ejemplo extraído de GameRedisRepository.ts
async saveGame(lobbyCode: string, state: GameState): Promise<void> {
  await gameRepository.save(lobbyCode, {
    ...state,
    // Deshidratación de objetos complejos
    scores: JSON.stringify(state.scores),
    hands: JSON.stringify(state.hands),
  });
}

async getGame(lobbyCode: string): Promise<GameState | null> {
  const data = await gameRepository.fetch(lobbyCode);
  return {
    ...data,
    // Hidratación con fallback seguro
    scores: JSON.parse((data.scores as string) || '{}'),
  } as unknown as GameState;
}
```

## 🔍 Índices de Búsqueda (initRedisIndices)

Para que los repositorios puedan hacer consultas con el método .search(), Redis necesita crear índices internos. Esto se ejecuta automáticamente al arrancar el servidor en el archivo de configuración base:

```typescript
export const initRedisIndices = async () => {
  await Promise.all([
    lobbyRepository.createIndex(),
    gameRepository.createIndex(),
    userSessionRepository.createIndex(),
    shopRepository.createIndex(),
  ]);
};
```
> **Nota para desarrollo:** Si añades un campo nuevo a un esquema y necesitas buscar por él (añadiendo la propiedad indexed: true), debes reiniciar el servidor para que el índice se regenere.

---

## ⏱️ Conexión con BullMQ (Workers)

Además de gestionar el estado del juego, nuestra instancia de Redis sirve como sistema de colas para **BullMQ**. BullMQ se encarga de los temporizadores asíncronos del juego (por ejemplo, forzar el paso de turno si un jugador no responde en 60 segundos o desactivar la Estrella Fugaz).

Exportamos las credenciales parseadas directamente desde nuestra configuración principal para alimentar la cola:

```typescript
// Extraído de src/infrastructure/redis.ts
const parsedUrl = new URL(redisUrlString);
export const bullmqConnection = {
  host: parsedUrl.hostname,
  port: parseInt(parsedUrl.port || '6379', 10),
  // ...
};
```