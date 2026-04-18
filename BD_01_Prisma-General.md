# ⬢ 1.1 Prisma ORM

Prisma es el ORM (Object-Relational Mapping) de última generación que utilizamos para interactuar con nuestra base de datos PostgreSQL. Su principal ventaja es que proporciona un **entorno 100% Type-Safe**, lo que significa que el compilador de TypeScript nos avisará si intentamos consultar un campo que no existe o si enviamos un tipo de dato erróneo.

---

## 📁 Estructura de Archivos

* **`prisma/schema.prisma`**: Es el archivo principal. Aquí se definen los modelos de datos, las relaciones y los enumerados. Es la "única fuente de verdad".
* **`generated/prisma/`**: Contiene el cliente de Prisma generado automáticamente. No debe editarse manualmente.
* **`src/infrastructure/prisma.ts`**: Es donde instanciamos el `PrismaClient`. Usamos una única instancia global para evitar agotar las conexiones a la base de datos.

---

## ⚙️ Flujo de Trabajo (Workflow)

Para mantener la base de datos sincronizada con el código, seguimos siempre estos pasos:

### 1. Modificar el Schema
Edita `prisma/schema.prisma` para añadir nuevos campos, modelos o relaciones.

### 2. Crear y Aplicar Migraciones
En desarrollo, ejecuta el siguiente comando para generar el archivo SQL y aplicarlo a tu base de datos local:

```bash
npx prisma migrate dev --name descripcion_del_cambio
```

### 3. Regenerar el Cliente y Poblar Datos (Seed)
Si los tipos de TypeScript no se actualizan automáticamente o necesitas cargar la información base de nuestro catálogo (cartas, colecciones, tableros), utiliza estos comandos simples:

Para actualizar el cliente de Prisma generado:
```bash
npx prisma generate
```

Para poblar la base de datos con los datos iniciales de prueba (seed):
```bash
npx prisma db seed
```
## 🛠️ Operaciones Comunes (CRUD)

### Lectura con Relaciones (Include)
Para obtener un usuario junto con su inventario completo en una sola consulta, utilizamos `include`:

```typescript
const user = await prisma.user.findUnique({
  where: { id_user: 1 },
  include: { 
    my_cards: true, 
    my_boards: true 
  }
});
```

### Transacciones Atómicas (`$transaction`)
**Vital para la economía y la integridad de los datos.** Asegura que si una parte de la operación falla, se revierta todo el bloque (evitando, por ejemplo, que se cobre dinero pero no se entregue el artículo).

```typescript
await prisma.$transaction(async (tx) => {
  // 1. Descontar monedas
  await tx.user.update({
    where: { id_user: userId },
    data: { coins: { decrement: price } }
  });

  // 2. Añadir cartas al inventario
  await tx.userCard.createMany({
    data: cardsArray.map(id => ({ id_user: userId, id_card: id }))
  });

  // 3. Registrar en el historial de compras
  await tx.purchaseHistory.create({
    data: { id_user: userId, purchase_type: 'CARD_PACK', coins_spent: price }
  });
});
```

---

## ✅ Buenas Prácticas y Rendimiento

1. **Optimización de Consultas (`select`):** Intenta no utilizar `include` ni traigas tablas enteras si solo necesitas leer un par de campos. Usa `select` para reducir drásticamente el consumo de memoria RAM y el tiempo de respuesta.
   ```typescript
   // ❌ Mal: Trae todo el objeto de usuario (contraseña, email, etc.)
   const user = await prisma.user.findUnique({ where: { id_user: 1 } });
   
   // ✅ Bien: Solo extrae el balance económico
   const userCoins = await prisma.user.findUnique({
     where: { id_user: 1 },
     select: { coins: true }
   });
   ```

2. **Paginación Obligatoria:** Cuando consultes el historial de compras, registros de partidas o el catálogo completo de cartas, utiliza límites (`take`) para evitar colapsar la memoria del servidor.
   ```typescript
   const history = await prisma.purchaseHistory.findMany({
     where: { id_user: userId },
     orderBy: { purchased_at: 'desc' },
     take: 25 // Límite estricto de elementos devueltos
   });
   ```

3. **Manejo Tipado de Errores:** Se recomienda evitar usar bloques `catch` genéricos. Utiliza la clase de error nativa de Prisma para identificar la causa exacta del fallo (por ejemplo, el código `P2002` indica que se violó una restricción `@unique`).
   ```typescript
   import { Prisma } from '@prisma/client';

   try {
     // Intento de creación...
   } catch (error) {
     if (error instanceof Prisma.PrismaClientKnownRequestError) {
       if (error.code === 'P2002') {
         throw { status: 409, message: 'El nombre de usuario o email ya está en uso.' };
       }
     }
     throw error;
   }
   ```

## 🔗 Enlaces Útiles
* [Documentación Oficial de Prisma](https://www.prisma.io/docs/)
* [Prisma Client API Reference](https://www.prisma.io/docs/reference/api-reference/prisma-client-reference)