# Practica 01 - 02 - Instalación y Fundamentos de Astro

**Nombre:** Sebastián Alvarado
**Correo Institucional:** salvaradom1@est.ups.edu.ec
**User GitHUB:** sebmrd

---

## Descripción del Proyecto
Este proyecto forma parte de la asignatura de **Programación y Plataformas Web**. Consiste en el desarrollo de "Astro Campus", un portal de contenido diseñado para ser construido de manera progresiva y modular. 

El repositorio documenta el avance a través de distintas prácticas guiadas, implementando desde la arquitectura inicial hasta la creación de componentes reutilizables y la gestión de múltiples rutas.

---

## Práctica 01: Instalación y Configuración
En el módulo inicial se estableció la base del proyecto utilizando una plantilla mínima para tener un control total sobre el código fuente desde el inicio. Se configuró el entorno con **Node.js**, **pnpm** y se estableció el motor de renderizado estático.

* **Logros técnicos:** Creación del proyecto base, configuración de `astro.config.mjs` con salida estática (`output: 'static'`) y limpieza de la ruta raíz (`index.astro`).

---

## Práctica 02: Fundamentos de Astro
Esta segunda iteración expande el portal integrando el sistema de componentes del framework y la generación de nuevas rutas[cite: 3]. El objetivo de esta fase es dominar la estructura básica de los archivos Astro, abarcando el uso de *frontmatter*, *templates*, estilos encapsulados y *props*[cite: 3].

### Objetivos Alcanzados
1. **Sistema de Componentes:** Creación de `RecursoCard.astro`, un componente reutilizable que implementa *props* fuertemente tipados mediante TypeScript (`interface Props`) para asegurar la integridad de los datos (título, URL y descripción)[cite: 3].
2. **Enrutamiento Basado en Archivos:** Implementación de una nueva vista creando el archivo `about.astro`, validando la generación automática de la ruta `/about` por parte del framework[cite: 3].
3. **Renderizado Condicional:** Uso de variables de entorno (`import.meta.env.PROD`) y operadores lógicos (`&&`, `!`) para renderizar condicionalmente advertencias en la interfaz dependiendo de si el entorno es de desarrollo o producción[cite: 3].
4. **Manejo de Arreglos:** Uso del método `.map()` nativo de JavaScript dentro del *template* JSX-like de Astro para iterar sobre listas de objetos y renderizar múltiples instancias del componente `RecursoCard`[cite: 3].

---

## Estructura Actualizada del Proyecto
La arquitectura actual refleja la modularización del sistema[cite: 3]:

* `src/pages/index.astro`: Punto de entrada principal con renderizado de listas de recursos[cite: 3].
* `src/pages/about.astro`: Nueva vista con información del equipo y renderizado condicional[cite: 3].
* `src/components/RecursoCard.astro`: Primer componente modular con estilos aislados (`scoped styles`)[cite: 3].
* `astro.config.mjs`: Archivo de configuración central.
* `package.json`: Definición de scripts y dependencias.

---

## Comandos Principales
| Comando | Acción |
| :--- | :--- |
| `pnpm dev` | Inicia el servidor de desarrollo local en `http://localhost:4321`. |
| `pnpm build` | Compila el proyecto y genera los archivos estáticos en `dist/`. |
| `pnpm preview` | Previsualiza localmente el sitio construido para producción. |
| `pnpm astro check` | Ejecuta validaciones de TypeScript y detecta errores en el código[cite: 3]. |

---

## Evidencias de Desarrollo
A continuación, se referencian las capturas de pantalla ubicadas en el directorio `assets/` que validan el cumplimiento de ambas prácticas:

**Práctica 01:**
1. `01-instalacion.png`: Proceso de instalación CLI.
2. `01-astro-info.png`: Validación del entorno (`astro info`).
3. `01-localhost.png`: Primera ejecución del servidor local.
4. `01-build.png`: Salida exitosa de la compilación de producción.

**Práctica 02:**
5. `02-index.png`: Captura de `http://localhost:4321` demostrando el uso del componente iterado[cite: 3].
6. `02-about.png`: Captura de `http://localhost:4321/about` demostrando el enrutamiento y renderizado condicional[cite: 3].

---

## Registro de Commits
Para mantener las buenas prácticas de control de versiones, el historial del repositorio refleja el siguiente flujo de trabajo:

**Fase 1:**
* `feat: create astro-campus project with minimal template`
* `config: add base astro.config.mjs with static output`
* `feat: update index.astro with initial home page`
* `docs: add README with project purpose`

**Fase 2:**
* `feat: add RecursoCard component with typed props`[cite: 3]
* `feat: update index.astro with resource list using RecursoCard`[cite: 3]
* `feat: add about.astro page with team info`[cite: 3]
* `feat: add conditional rendering for environment mode`[cite: 3]

---