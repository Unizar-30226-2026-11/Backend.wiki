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

### 3. Regenerar el Cliente y Poblar Datos (Seed)
Si los tipos de TypeScript no se actualizan automáticamente o necesitas cargar la información base de nuestro catálogo (cartas, colecciones, tableros), utiliza estos comandos simples:

Para actualizar el cliente de Prisma generado:
\`\`\`bash
npx prisma generate
\`\`\`

Para poblar la base de datos con los datos iniciales de prueba (seed):
\`\`\`bash
npx prisma db seed
\`\`\`