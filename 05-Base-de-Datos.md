# 🗄️ 1. Base de Datos General

Este sistema utiliza una **arquitectura de datos híbrida** diseñada para maximizar el rendimiento, la escalabilidad y la fiabilidad de la aplicación. Para lograrlo, combinamos dos tecnologías principales: **PostgreSQL** como nuestro almacenamiento persistente y **Redis** como nuestra capa de aceleración y estados volátiles.

---

## 🏗️ Resumen de la Arquitectura

1. **Almacenamiento Persistente (PostgreSQL):** Es nuestra "fuente de la verdad absoluta". Aquí reside toda la información crítica que no puede perderse, como los perfiles de los usuarios, la economía, sus inventarios (cartas, tableros), sus amigos, el historial de compras y el registro histórico de las partidas. Todo esto lo gestionamos mediante **Prisma ORM**.
2. **Capa en Memoria (Redis):** Se encarga de todo lo que necesita velocidad extrema (latencia < 5ms). Lo utilizamos para almacenar los estados volátiles en tiempo real (como los Códigos de Sala para los lobbies y el matchmaking) y como capa de caché temporal para aligerar las consultas pesadas de PostgreSQL.

---

## 🛠️ Herramientas de Administración Integradas

Para facilitar el desarrollo, la depuración y la auditoría de los datos, el proyecto cuenta con herramientas integradas listas para usar.

### Prisma Studio
Es nuestro panel de administración visual principal. Permite explorar las relaciones entre tablas de PostgreSQL, visualizar los inventarios de los jugadores y realizar ediciones o búsquedas rápidas sin necesidad de escribir consultas SQL manualmente.

* **Comando para iniciar:** `npx prisma studio`
* **Acceso local:** [http://localhost:5555](http://localhost:5555)

---

## 📚 Explora esta sección

Para profundizar en las guías técnicas de cada tecnología y entender su implementación específica en nuestro backend, consulta las siguientes subpáginas:

* ➡️ **[1.1 Prisma](BD_01_Prisma-General):** Flujo de trabajo, migraciones, operaciones CRUD avanzadas y uso de transacciones.
* ➡️ **[1.2 Redis](BD_02_Redis-General):** Gestión de conexiones, Lobbies (Salas) y almacenamiento de estados en tiempo real.
* ➡️ **[1.3 Estrategia de Caché](BD_03_Estrategia-de-Cache):** Detalles de nuestro patrón *Cache-Aside*, tiempos de vida (TTL) y reglas de invalidación.