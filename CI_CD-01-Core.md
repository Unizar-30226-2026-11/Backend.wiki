# Integración Continua (CI): Tests del Motor

Para garantizar que el corazón del juego (`DixitEngine`, `StandardStrategy`, `StellaStrategy`) se mantenga estable a medida que el proyecto crece, hemos implementado un flujo de **Integración Continua (CI)** utilizando GitHub Actions. 

Este sistema ejecuta automáticamente nuestra suite de pruebas unitarias y de integración en la nube, bloqueando posibles errores antes de que lleguen a producción.

## 🚀 Cuándo se ejecutan los tests (Triggers)

El workflow está optimizado para no consumir recursos innecesarios. **No se ejecuta en cada commit del proyecto**, sino que sigue unas reglas estrictas:

* **Ramas protegidas:** Solo reacciona ante eventos de tipo `push` o `pull_request` dirigidos a las ramas principales: `main` y `develop`.
* **Filtro de Rutas (`paths`):** Los tests solo se disparan si el commit incluye modificaciones en los archivos críticos del motor o sus interfaces. Específicamente, vigila los cambios en:
  * `src/core/engines/**` (Lógica del motor y estrategias).
  * `src/shared/types/**` (Contratos, acciones y estado global).

*Nota: Si subes cambios exclusivamente al frontend, a la documentación o a otras carpetas, GitHub Actions ignorará el commit y no ejecutará los tests del motor.*

## ⚙️ Entorno de Ejecución (Jobs)

Cuando las condiciones anteriores se cumplen, GitHub levanta un entorno virtual temporal con las siguientes características:

* **Sistema Operativo:** Ubuntu Linux (`ubuntu-latest`).
* **Entorno:** Node.js v20.
* **Caché:** Utiliza caché de `npm` para acelerar la instalación de dependencias en ejecuciones sucesivas.

## 🛠 Pasos del Flujo de Trabajo

El proceso automatizado (`tests.yml`) realiza secuencialmente las siguientes tareas:

1. **Checkout:** Clona el código del repositorio en la máquina virtual.
2. **Setup Node:** Prepara el entorno de ejecución de Node.js.
3. **Instalación (`npm ci`):** Instala las dependencias exactas del proyecto basándose en el archivo `package-lock.json`.
4. **Validación (`npx jest engine`):** Ejecuta exclusivamente los tests vinculados al motor del juego. 

Si todos los tests pasan, el commit se marcará con un **✅ (Éxito)**. Si algún test falla, se marcará con una **❌ (Error)** y, en caso de estar en un Pull Request, se podrá bloquear la opción de hacer *merge* hasta que se solucione.
