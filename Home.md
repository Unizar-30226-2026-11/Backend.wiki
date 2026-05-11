# Bienvenido a la Wiki del Backend

¡Bienvenido a la documentación del proyecto Backend! Este proyecto es una API REST desarrollada con Node.js, Express y TypeScript.

## 📚 Contenido de la Wiki

### 📖 Guías
- **[Instalación y Configuración](02-Instalación-y-Configuración)** - Guía para configurar el entorno de desarrollo
- **[Desarrollo](03-Desarrollo)** - Guía para desarrolladores

### 🏗️ Arquitectura
- **[Arquitectura del Proyecto](04-Arquitectura-del-Proyecto)** - Estructura y organización del código
- **[Base de Datos](05-Base-de-Datos)** - Información sobre Prisma y el esquema de la base de datos
- **[Diccionario de Datos](06-Diccionario-de-Datos)** - Identificadores y formatos de datos
- **[Sockets](Sockets-y-Services-relacionados)** - Sockets y servicios relacionados
### 🎮 Game Core
- **[Tipos y Arquitectura del Estado](Core-01-Types)** - Modelos de datos y arquitectura del estado del juego
- **[Motor Principal (DixitEngine)](Core-02-Dixit-Engine)** - Cerebro central que gestiona las transiciones de estado
- **[Patrón Strategy](Core-03-Strategy)** - Implementación del patrón Strategy para modos de juego
- **[Estrategia Dixit](Core-04-Dixit-Strategy)** - Lógica específica del modo Dixit estándar
- **[Estrategia Stella](Core-05-Stella-Strategy)** - Lógica específica de Stella: Dixit Universe
- **[Tests Dixit](Core-06-Dixit-Test)** - Tests unitarios para la estrategia de Dixit estándar
- **[Tests Stella](Core-07-Stella-Test)** - Tests unitarios para la estrategia de Stella

### Sockets🔌
* [Resumen de integración de los sockets](Guía-de-Integración-WebSocket)
  * [Conexión, Autenticación, Reconexión y Sesión](Conexión,-Autenticación,-Reconexión-y-Sesión)
  * [Guía del Lobby](Lobby-Sockets)
  * [Guía de la partida](Sockets-Partida)

### 🔌 API Reference
- **[API Reference](API-01-Reference)** - Referencia general de la API REST
  - [🔐 Auth API](API-02-Auth) - Endpoints de autenticación
  - [👤 Users API](API-03-Users) - Gestión de usuarios
  - [👥 Friends API](API-04-Friends) - Sistema de amigos
  - [🛒 Shop API](API-05-Shop) - Tienda del juego
  - [📦 Collections API](API-06-Collections) - Colecciones y mazos
  - [🎮 Lobbies API](API-07-Lobbies) - Salas de juego


### 🔄 Sistema de Sync
- **[Sync General](Sync-01-General)** - Orquestador para ejecutar todos los scripts `sync-*`
- **[Sync de Cartas](Sync-02-Cartas)** - Subida de cartas y sincronización DB/Storage
- **[Sync de Tableros](Sync-03-Tableros)** - Sincronización de boards en DB/Storage
- **[Sync de UserHack](Sync-04-UserHack)** - Creación y configuración del usuario especial Keystudios

### ⚙️ CI/CD - Github Actions
- **[Build CI/CD](CI_CD-01-Build)** - Comprobación de compilación y generación de artefactos
- **[Dev CI/CD](CI_CD-02-Dev)** - Validación de arranque en modo desarrollo
- **[Docker CI/CD](CI_CD-03-Docker)** - Publicación de la imagen Docker del backend
- **[Tests CI/CD](CI_CD-04-Tests)** - Integración continua y despliegue automático

## 🚀 Inicio Rápido

```bash
# Clonar el repositorio
git clone https://github.com/Unizar-30226-2026-11/Backend.git

# Instalar dependencias
npm install

# Configurar variables de entorno
cp .env.example .env

# Ejecutar en modo desarrollo
npm run dev
```

## 🛠️ Stack Tecnológico

- **Node.js** - Entorno de ejecución
- **TypeScript** - Lenguaje de programación
- **Express** - Framework web
- **Prisma** - ORM para base de datos
- **PostgreSQL** - Base de datos (Supabase)
- **Docker** - Contenedorización
- **ESLint & Prettier** - Linting y formateo de código

## 📝 Recursos Adicionales

- [Repositorio en GitHub](https://github.com/Unizar-30226-2026-11/Backend)
- [Issues](https://github.com/Unizar-30226-2026-11/Backend/issues)

## 🤝 Contribuir

Para contribuir al proyecto, consulta la sección de [Desarrollo](03-Desarrollo).
