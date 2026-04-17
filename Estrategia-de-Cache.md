# 🚀 1.3 Estrategia de Caché

Para reducir drásticamente la carga de lecturas en PostgreSQL y lograr tiempos de respuesta ultrarrápidos (latencia < 5ms), hemos implementado una sólida capa de aceleración en Redis basada en el patrón arquitectónico **Cache-Aside (Lazy Loading)**.

---

## 🧠 Patrón Cache-Aside: Funcionamiento Base

Nuestra API no consulta Redis y PostgreSQL de forma paralela, sino que sigue un flujo estricto y secuencial para garantizar la consistencia:

1. **Lectura (Cache Hit):** El sistema busca primero el dato solicitado en Redis. Si existe, la petición termina ahí y el dato se devuelve inmediatamente al cliente.
2. **Lectura (Cache Miss):** Si el dato no existe en Redis (o expiró), el sistema ejecuta la consulta pesada contra PostgreSQL, guarda el resultado en Redis asignándole un Tiempo de Vida (TTL), y finalmente lo devuelve al cliente.
3. **Escritura e Invalidación:** Cada vez que un dato es modificado o eliminado en PostgreSQL (por ejemplo, al aceptar una solicitud de amistad), el backend ejecuta una orden de invalidación que borra la clave correspondiente en Redis. Esto obliga a que el próximo lector sufra un *Cache Miss* y obtenga los datos frescos, reiniciando el ciclo.

---

## 🏷️ Nomenclatura de Claves (Caché Pura)

Para mantener el orden en memoria y evitar colisiones, utilizamos un patrón estricto de nomenclatura separado por dos puntos (/:/). El namespace para la caché pura siempre es /cache/.

/namespace : dominio : subdominio : identificador/

### 👤 Usuario (/UserService/)
* /cache:user:profile:{u_id}/ -> Datos básicos y tablero activo.
* /cache:user:economy:{u_id}/ -> Balance de monedas.
* /cache:user:cards:{u_id}/ -> Inventario de cartas físicas.
* /cache:user:boards:{u_id}/ -> Tableros desbloqueados.
* /cache:user:decks:{u_id}/ -> Listado de mazos del jugador.
* /cache:deck:{d_id}/ -> Contenido de un mazo específico.

### 🤝 Social (/FriendService/)
* /cache:friends:confirmed:{u_id}/ -> Grafo social (amigos).
* /cache:friends:pending:{u_id}/ -> Solicitudes recibidas en espera.

### 📖 Catálogo (/CollectionService/)
* /cache:collections:all/ -> Listado maestro de colecciones.
* /cache:collection:id:{col_id}/ -> Metadatos de una colección.
* /cache:collection:cards:{col_id}/ -> Cartas pertenecientes a la colección.

---

## 🛠️ Implementación Técnica (`cache.utils.ts`)

Para evitar duplicar código en todos los servicios, hemos centralizado esta lógica en utilidades genéricas ubicadas en `src/shared/utils/cache.utils.ts`.

### Envoltorio `getCachedData`
Cualquier consulta que requiera caché se envuelve en esta función, pasándole la clave de Redis, el TTL y el callback a ejecutar en caso de *Cache Miss*:

```typescript
// Ejemplo de uso en FriendService
return getCachedData(`cache:friends:confirmed:u_${userId}`, TTL.ONE_HOUR, async () => {
  return await prisma.friendships.findMany({ ... });
});
```

### Invalidador `invalidateCache`
Se utiliza inmediatamente después de transacciones de escritura (Create, Update, Delete) para limpiar el estado obsoleto:

```typescript
await prisma.friendships.update({ ... });
await invalidateCache(`cache:friends:confirmed:u_${userId}`);
```

---

## ⏱️ Tiempos de Vida (TTL) y Políticas

No todos los datos mutan a la misma velocidad. Hemos configurado tres políticas de expiración distintas según el dominio del dato:

* **Estándar (3600s / 1 Hora):** Utilizado para perfiles de usuario, inventarios y listas de amigos. Balancea frescura de datos con rendimiento.
* **Estático (86400s / 24 Horas):** Utilizado para catálogos del juego (Colecciones y Cartas). Al ser datos de "solo lectura" que cambian rara vez mediante parches, reducimos al mínimo las llamadas a la BD.
* **Dinámico (Cálculo a Medianoche):** Utilizado para la Tienda Diaria (`cache:shop:daily:u_{id}`). El TTL no es fijo, sino que el servidor calcula los segundos exactos restantes hasta las `00:00:00 UTC` del día siguiente para que las ofertas expiren sincronizadamente.

---

## 🧬 Casos Avanzados: Caché Híbrida (Ej. Tienda Diaria)

Hay escenarios donde un dato cacheado contiene elementos estáticos (las ofertas del día) y estados altamente volátiles (si el usuario ya compró esa oferta hace 5 minutos). 

Para resolver esto sin invalidar y recalcular toda la tienda constantemente, utilizamos un **Patrón Híbrido**:

1. Se recupera el bloque pesado de la tienda desde Redis.
2. Se realiza una consulta relámpago a PostgreSQL para comprobar *únicamente* las transacciones de las últimas horas.
3. Se inyecta la información en tiempo real (por ejemplo, el flag `isPurchased: true`) en el objeto recuperado de Redis antes de enviarlo al frontend.

```typescript
// Lógica extraída de ShopService
const cachedShop = await ShopRedisRepository.getDailyShop(userId);

if (cachedShop) {
  // Inyección de estado al vuelo usando PostgreSQL como verdad absoluta
  return {
    ...cachedShop,
    cardPackOffer: {
      ...cachedShop.cardPackOffer,
      isPurchased: boughtPackToday // Booleano calculado en tiempo real
    }
  };
}
```
> **Nota de Arquitectura:** Esta técnica nos permite mantener la velocidad brutal de Redis y, al mismo tiempo, cerrar por completo la puerta a vulnerabilidades de desincronización en la economía del juego.