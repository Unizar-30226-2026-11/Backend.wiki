# 📖 2. Diccionario de Datos

El Diccionario de Datos es la referencia técnica principal para entender cómo estructuramos, almacenamos y relacionamos toda la información dentro de nuestro ecosistema.

Dado que nuestra arquitectura es híbrida, hemos dividido este diccionario en dos grandes bloques según la tecnología y la naturaleza temporal de los datos.

---

## 🗂️ Organización del Diccionario

### ➡️ [2.1 Prisma (PostgreSQL)](Prisma-Diccionario)
Aquí encontrarás la definición exhaustiva de nuestro **Almacenamiento Persistente**. Es el esquema relacional que actúa como la única fuente de la verdad para el juego.
* **¿Qué contiene?** * Perfiles de Usuario y Autenticación.
  * Inventarios (Cartas, Mazos, Tableros).
  * Catálogo del Juego (Colecciones y Cartas base).
  * Grafo Social (Amistades).
  * Economía e Historial de Compras.
* **Características:** Alta integridad, relaciones estrictas (Foreign Keys), validación estática y permanencia a largo plazo.

### ➡️ [2.2 Redis (Redis-OM)](Redis-Diccionario)
Aquí detallamos las estructuras de nuestra **Base de Datos en Memoria**. Al no ser relacional, utilizamos esquemas de objetos JSON para modelar datos rápidos y volátiles.
* **¿Qué contiene?**
  * Lobbies (Salas de espera y emparejamiento).
  * Estado de la Partida (GameState) con puntuaciones y turnos en tiempo real.
  * Sesiones de usuario (Control de desconexiones).
  * Tienda Diaria Efímera (DailyShop).
* **Características:** Esquemas flexibles, sin integridad referencial estricta, tiempos de vida programados (TTL) y latencia ultrabaja.

---

## 📌 Convenciones de Lectura

Al navegar por las siguientes subpáginas, encontrarás tablas que describen cada entidad con el siguiente formato:

* **Campo:** El nombre exacto de la variable o columna en el código.
* **Tipo:** El tipo de dato (String, Int, Boolean, JSON, etc.).
* **Restricciones:** Si es un campo obligatorio, único (Unique), o si tiene un valor por defecto (Default), etc.
* **Descripción:** El propósito de negocio de ese dato en el juego.

Elige una de las subpáginas arriba para explorar los esquemas en detalle.