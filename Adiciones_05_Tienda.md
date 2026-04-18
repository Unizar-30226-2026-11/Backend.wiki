# 🛒 4. La Tienda Diaria (Economía)

El **ShopService** genera un escaparate personalizado para cada jugador que rota diariamente, combinando el inventario relacional de PostgreSQL con la velocidad de Redis.

---

## 🔄 Rotación y Temporizador (TTL)
La tienda se genera dinámicamente la primera vez que el jugador entra en el día. 
En ese momento, el servidor calcula los segundos exactos que faltan hasta las **00:00:00 UTC** de la próxima medianoche y le asigna ese valor como Tiempo de Vida (TTL) a los datos guardados en Redis. A medianoche, Redis destruye todas las tiendas simultáneamente, obligando al sistema a generar nuevas ofertas al día siguiente.

---

## 🎁 Algoritmo de Ofertas y Descuentos
Para garantizar una progresión justa, el servidor cruza el catálogo completo con el inventario personal del usuario, asegurándose de ofrecer **solo artículos que el jugador no posee (excepto en los packs)**.

* **Cartas Individuales:** 3 cartas aleatorias al 100% de su valor según su rareza base (Común 100, Infrecuente 300, Especial 800, Epic 1500, Legendary 3000).
* **Sobre Diario (pack_daily):** 5 cartas aleatorias empaquetadas con un **25% de descuento** sobre la suma del valor de sus rarezas.
* **Colección Completa:** Una colección que el usuario no tenga completa, aplicando un **20% de descuento** sobre el valor de las cartas que le faltan para completarla.
* **Tablero:** 1 tablero cosmético aleatorio que no esté en su propiedad.

> **💡 Economía Limpia:** Tras aplicar los porcentajes de descuento, el servidor utiliza la función **calculateCleanPrice()**. Esto redondea matemáticamente los precios finales al múltiplo de 5 más cercano, evitando que los usuarios terminen con cifras de monedas irregulares en su cartera.

---

## 🔒 Seguridad en las Transacciones
Toda compra utiliza el sistema de **Transacciones Atómicas** de Prisma (**$transaction**). 

El servidor realiza tres pasos en bloque: 
1. Descuenta las monedas del saldo.
2. Añade los artículos al inventario.
3. Genera el recibo histórico en la base de datos (**PurchaseHistory**).

Si cualquiera de estos pasos falla (por ejemplo, si el saldo es insuficiente, o si un atacante intenta comprar un artículo que ya posee), **toda la operación se revierte automáticamente**. Esto garantiza que los jugadores jamás pierdan sus monedas por un error de red o de sincronización.