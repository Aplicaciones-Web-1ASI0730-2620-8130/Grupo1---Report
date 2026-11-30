# Product Implementation, Validation & Deployment
<a id="product-implementation-validation-deployment"></a>

## 5.1. Software Configuration Management
<a id="5-1-software-configuration-management"></a>

En esta sección el equipo establece las decisiones y convenciones que permiten mantener la consistencia durante el ciclo de vida de los productos digitales de EcoRoad: Landing Page, Frontend Web Application y Web Services.

### 5.1.1. Software Development Environment Configuration
<a id="5-1-1-software-development-environment-configuration"></a>

#### Project Management
Para la coordinación del proyecto y el seguimiento del trabajo colaborativo se utilizaron plataformas de comunicación, almacenamiento y gestión ágil. El código fuente del informe, la Landing Page y la Web Application se centralizó en una organización pública de GitHub. Las reuniones virtuales del equipo y las coordinaciones diarias se realizaron mediante Discord y WhatsApp, mientras que la planificación y asignación de tareas de cada Sprint se gestionó en Trello.

* **Coordinación de código y repositorios:** GitHub — https://github.com/
* **Reuniones virtuales y syncs:** Discord — https://discord.com/
* **Comunicación diaria:** WhatsApp — https://www.whatsapp.com/
* **Organización y seguimiento de tareas (Sprint Board):** Trello — https://trello.com/

#### Requirements Management
Durante el análisis y la especificación de requisitos se empleó UXPressia para diseñar los User Personas, Empathy Maps, Journey Maps e Impact Maps. Se utilizó Miro para la construcción de los tableros de EventStorming.

* **User Personas, Empathy Maps, Journey Maps e Impact Map:** UXPressia — https://uxpressia.com/
* **EventStorming:** Miro — https://miro.com/
* **Gestión de User Stories y Sprint Backlog:** Trello — https://trello.com/

#### Product UX/UI Design
Para la concepción visual de la Landing Page y de la Web Application, el equipo empleó Figma. Se elaboraron wireframes, mock-ups y prototipos para validar la estructura visual, la paleta de colores y la disposición de las secciones antes de su implementación.

* **Wireframes, Mock-ups y Prototypes:** Figma — https://www.figma.com/

#### Software Development
La Landing Page se implementó con HTML5, CSS3 y JavaScript. La Frontend Web Application se implementó con Vue 3, Vue Router y PrimeVue; Vite se utiliza para construirla y Node.js para las tareas de desarrollo. Durante el Sprint 2 se utilizó una Fake API en Node.js. En el Sprint 3 se integró la aplicación con Web Services reales implementados en C# con ASP.NET Core, Entity Framework Core y MySQL.

* **IDEs y editores:** Visual Studio Code — https://code.visualstudio.com/ ; WebStorm — https://www.jetbrains.com/webstorm/ ; JetBrains Rider (para C#) — https://www.jetbrains.com/rider/
* **Gestor de IDEs:** JetBrains Toolbox — https://www.jetbrains.com/toolbox-app/
* **Entorno de ejecución:** Node.js LTS — https://nodejs.org/
* **Framework y bibliotecas frontend:** Vue 3 — https://vuejs.org/ ; PrimeVue — https://primevue.org/ ; Vite — https://vite.dev/
* **Framework backend:** ASP.NET Core / .NET SDK — https://dotnet.microsoft.com/download
* **Control de versiones:** Git — https://git-scm.com/downloads

#### Software Documentation
El informe del proyecto se redacta en archivos Markdown (.md) dentro del repositorio del informe en GitHub. En el Sprint 3 los Web Services publicaron un documento OpenAPI y una referencia interactiva con Scalar.

* **Informe:** Markdown en GitHub — https://github.com/Aplicaciones-Web-1ASI0730-2620-8130/Grupo1---Report
* **Documentación de Web Services:** OpenAPI y Scalar — https://ecoroad-back-end-production.up.railway.app/scalar

#### Software Deployment
La Landing Page se publica en GitHub Pages. La primera versión de la Web Application se publicó en Vercel durante el Sprint 2; la versión integrada del Sprint 3 se publica en Railway junto con el backend ASP.NET Core y MySQL.

* **Landing Page:** GitHub Pages — https://pages.github.com/
* **Primera versión del frontend (Sprint 2):** Vercel — https://vercel.com/
* **Versión integrada (Sprint 3):** Railway — https://railway.com/

### 5.1.2. Source Code Management
<a id="5-1-2-source-code-management"></a>

El equipo gestiona el código fuente mediante **GitHub** como plataforma de control de versiones, organizado bajo una organización pública que agrupa los repositorios de cada producto digital del proyecto.

| Producto | Repositorio | Despliegue |
| :--- | :--- | :--- |
| Project Report | https://github.com/Aplicaciones-Web-1ASI0730-2620-8130/Grupo1---Report | — |
| Landing Page | https://github.com/Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-LandingPage | https://aplicaciones-web-1asi0730-2620-8130.github.io/EcoRoad-LandingPage/ |
| Frontend Web Application | https://github.com/Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | https://ecoroad-frontend-production.up.railway.app/ |
| Web Services | https://github.com/Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-Back-End | https://ecoroad-back-end-production.up.railway.app/scalar |

#### GitFlow Workflow

El equipo documentó **GitFlow** como modelo de ramificación para el trabajo inicial. El historial de los repositorios también registra commits directos y Pull Requests de integración en etapas posteriores; por ello, la siguiente lista describe el flujo previsto y no una regla cumplida por todos los cambios:

- **`main`**: rama principal que contiene la versión estable publicada. Solo recibe merges desde `release` o `hotfix`.
- **`develop`**: rama de integración donde se consolidan los features completados antes de pasar a producción.
- **Feature branches**: se crean desde `develop` y se integran de vuelta a `develop` mediante Pull Request. Convenciones:
  - Project Report: `featureNN/Chapter-<número>-<nombre-del-capítulo>`, por ejemplo `feature50/Chapter-V-product-implementation-validation-and-deployment`.
  - Landing Page: `feature/<nombre-sección>`, por ejemplo `feature/hero-section`.
  - Frontend Web Application: `ft-<Bounded-Context>`, una rama por bounded context, por ejemplo `ft-Project-and-Road-Site-Management` o `ft-Incident-and-Remediation-Management`.
- **`release/<versión>`**: rama de preparación de una nueva versión. Se crea desde `develop` al cierre del Sprint. Ejemplo: `release/1.0.0`.
- **`hotfix/<descripción>`**: rama para correcciones críticas en producción. Se crea desde `main`. Ejemplo: `hotfix/fix-cta-redirect`.

#### Semantic Versioning

Para el nombramiento de versiones se aplica **Semantic Versioning 2.0.0** con el formato `MAJOR.MINOR.PATCH`:
- `MAJOR`: cambios incompatibles con versiones anteriores.
- `MINOR`: nuevas funcionalidades compatibles con versiones anteriores.
- `PATCH`: correcciones de errores compatibles con versiones anteriores.

Las versiones `v1.0.0` y `v1.1.0` mencionadas en la planificación describen hitos previstos. Antes de declararlas versiones publicadas en este informe se deben comprobar las etiquetas correspondientes en Git. El despliegue del Sprint 3 se identifica aquí por sus commits y direcciones, sin asignarle un número de versión no verificado.

#### Conventional Commits

Para los mensajes de commit, el equipo aplica la especificación **Conventional Commits**, usando el formato:

```
<type>(<scope>): <description>
```

Los tipos permitidos son:
- `feat`: nueva funcionalidad.
- `fix`: corrección de error.
- `docs`: cambios en documentación.
- `style`: cambios de formato que no afectan la lógica.
- `refactor`: reestructuración de código sin cambio funcional.
- `chore`: tareas de mantenimiento (dependencias, configuración).
- `test`: adición o modificación de pruebas.

Ejemplos aplicados al proyecto:
```
docs(chapter5): add sprint 2 development evidence
feat(projects): manage road sections and work fronts
feat(incidents): add incident lifecycle and remediation board
fix(deploy): serve demo API and authentication on Vercel
feat(landing): link sign-in to deployed frontend
```

### 5.1.3. Source Code Style Guide & Conventions
<a id="5-1-3-source-code-style-guide-conventions"></a>

El equipo adopta las siguientes guías de estilo y convenciones de codificación para garantizar uniformidad y legibilidad en todos los productos. Toda nomenclatura en el código se redacta en **inglés**.

#### HTML5 & CSS3 (Landing Page y templates de la Web Application)
- Se aplica la guía **W3Schools HTML Style Guide and Coding Conventions**: estructura semántica, indentación con 2 espacios, elementos y atributos en minúsculas y uso de comillas dobles.
- Se aplica la guía **Google HTML/CSS Style Guide**: nombres de clases en `kebab-case`, se evita el uso de selectores de ID en CSS y se priorizan las propiedades abreviadas.
- El lenguaje de diseño se basa en **Material Design**.

#### JavaScript & Vue (Frontend Web Application)
- Se aplica la **Vue Style Guide** oficial: componentes con nombres multi-palabra, archivos de componentes en `kebab-case` (por ejemplo `project-list.vue`, `incident-board.vue`) y props declaradas de forma detallada.
- Se aplican **Google JavaScript Style Guide**, **MDN JavaScript guidelines** y **W3C JavaScript Style Guide**: `camelCase` para variables y funciones, `PascalCase` para clases, `const`/`let` en lugar de `var` y módulos ES.
- El código se organiza por bounded context y por capas: `domain`, `application`, `infrastructure` y `presentation` (por ejemplo `src/projects/presentation/views/project-list.vue`).
- Los componentes de interfaz se construyen con **PrimeVue**.

#### C# & ASP.NET Core (Web Services)
- Se aplican las **C# Coding Conventions** de Microsoft: `PascalCase` para clases, métodos y propiedades públicas; `camelCase` para parámetros y variables locales; prefijo `I` para interfaces.
- Se emplean controladores con sufijo `Controller`, rutas bajo `/api/` (por ejemplo `/api/projects`) e inyección de dependencias. Los contratos reales se consultan en la documentación OpenAPI publicada.

#### Gherkin (Acceptance Criteria)
- Se aplican las **Gherkin Conventions for Readable Specifications**: un solo nivel de indentación para `Given/When/Then`, escenarios redactados en tercera persona y en tiempo presente, sin referencias a detalles de interfaz.

### 5.1.4. Software Deployment Configuration
<a id="5-1-4-software-deployment-configuration"></a>

En esta sección se describe la configuración de despliegue de los productos digitales hasta el Sprint 3. Se conserva el despliegue de Vercel como antecedente histórico del Sprint 2.

#### Landing Page — GitHub Pages

El Landing Page de EcoRoad se despliega como sitio web estático mediante **GitHub Pages**, directamente desde su repositorio.

1. Asegurarse de que la rama `main` contiene `index.html` y la carpeta `assets/` del Landing Page.
2. Ingresar al repositorio en GitHub y navegar a **Settings > Pages**.
3. En la sección **Source**, seleccionar la rama `main` y la carpeta `/ (root)`.
4. Hacer clic en **Save**. GitHub Pages genera automáticamente la URL de despliegue.
5. Verificar el sitio desplegado en https://aplicaciones-web-1asi0730-2620-8130.github.io/EcoRoad-LandingPage/

Cualquier push a la rama `main` actualiza automáticamente el sitio desplegado.

#### Frontend Web Application — Vercel

La primera versión de la Web Application de EcoRoad (Vue 3 + Vite) se desplegó en **Vercel**, conectado al repositorio `EcoRoad-FrontEnd`. Esta configuración corresponde al Sprint 2 y no a la versión integrada actual.

1. Ingresar a https://vercel.com/ con la cuenta de GitHub del equipo y seleccionar **Add New > Project**.
2. Importar el repositorio `Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd`.
3. Configurar el proyecto: **Root Directory** `./`, **Build Command** `npm run build` y **Output Directory** `dist`.
4. El archivo `vercel.json` del repositorio define las reglas de *rewrite*: las rutas `/api/*` se dirigen a la función serverless `api/index.js`, que expone la Fake API, y el resto de rutas se dirige a `index.html` para que Vue Router resuelva la navegación de la SPA.
5. Hacer clic en **Deploy**. Vercel construye la aplicación y publica la URL https://ecoroad-frontend-ddli-peach.vercel.app/
6. Cada push a la rama configurada genera un nuevo despliegue de forma automática.

#### Versión integrada — Railway

En el Sprint 3 se publicaron servicios separados para el frontend Vue, el backend ASP.NET Core y MySQL en el entorno `production` de Railway. El backend se construye con el `Dockerfile` del repositorio y recibe la conexión a la base de datos mediante `ConnectionStrings__DefaultConnection`, cuyo valor no se incluye en el informe. El frontend público utiliza el backend real. La Landing Page en GitHub Pages apunta a `https://ecoroad-frontend-production.up.railway.app` mediante `assets/app-config.js`. La evidencia visual y las direcciones de los servicios se presentan en 5.2.3.7.

## 5.2. Landing Page, Services & Applications Implementation
<a id="5-2-landing-page-services-applications-implementation"></a>

### 5.2.1. Sprint 1
<a id="5-2-1-sprint-1"></a>

#### 5.2.1.1. Sprint Planning 1
<a id="5-2-1-1-sprint-planning-1"></a>

El Sprint 1 se planificó con el propósito de implementar y desplegar la primera versión del Landing Page de EcoRoad. A continuación se resume la reunión de Sprint Planning.

| Sprint # | Sprint 1 |
| :--- | :--- |
| **Sprint Planning Background** | |
| Date | 2026-09-16 |
| Time | 07:00 PM |
| Location | Reunión virtual vía Discord |
| Prepared By | Pancorbo Amorós, Italo Raul |
| Attendees | Taza Curay, Eduardo Miguel / Roman Lopez, Miguel Angel Junior / Guillen Chavez, Eduardo Martín / Salcedo Muñoz, Andy Alfredo Hipolito / Pancorbo Amorós, Italo Raul |
| Sprint 0 Review Summary | Al ser el primer Sprint del proyecto, no existe un Sprint anterior. Se parte del Product Backlog inicial y de los artefactos de diseño elaborados en los capítulos previos. |
| Sprint 0 Retrospective Summary | El equipo acordó establecer estándares de trabajo desde el inicio: aplicar GitFlow, Conventional Commits y dividir las responsabilidades de implementación del Landing Page por secciones entre los miembros. |
| **Sprint Goal & User Stories** | |
| Sprint 1 Goal | Our focus is on delivering a fully deployed and navigable Landing Page for EcoRoad. We believe it delivers a clear understanding of the value proposition to potential clients from both target segments (road construction companies and road maintenance and rehabilitation companies). This will be confirmed when visitors can navigate all sections of the Landing Page, identify the environmental monitoring features, compare subscription plans, and access the call-to-action buttons for each segment. |
| Sprint 1 Velocity | 20 Story Points |
| Sum of Story Points | 19 Story Points |

#### 5.2.1.2. Aspect Leaders and Collaborators
<a id="5-2-1-2-aspect-leaders-and-collaborators"></a>

Para el Sprint 1, los aspectos de trabajo se organizan en torno a las secciones del Landing Page y la configuración del entorno de desarrollo y despliegue. Cada aspecto cuenta con un líder responsable de su implementación y uno o más colaboradores de apoyo.

| Team Member | GitHub Username | Hero & Navbar | Plans Section | Features Section | Contact Form | Deployment & Config |
|:---|:---|:---:|:---:|:---:|:---:|:---:|
| Taza Curay, Eduardo Miguel | Edutaza10 | L | C | | | C |
| Roman Lopez, Miguel Angel Junior | MiguelRomn | C | | L | C | C |
| Guillen Chavez, Eduardo Martín | Eduardox30-wq | C | | C | L | |
| Salcedo Muñoz, Andy Alfredo Hipolito | Andy777sdw | | L | C | | C |
| Pancorbo Amorós, Italo Raul | pancorboitalo-design | | C | C | | L |

*L = Leader | C = Collaborator*

#### 5.2.1.3. Sprint Backlog 1
<a id="5-2-1-3-sprint-backlog-1"></a>

El objetivo principal de este Sprint es implementar y desplegar la primera versión del Landing Page de EcoRoad, cubriendo las secciones de presentación de valor, funcionalidades, planes de suscripción, testimonios y formulario de contacto, con call-to-action diferenciados para cada segmento objetivo.

<img src="../assets/images/trello.jpeg" alt="Sprint Board - Sprint 1">

[Tablero de Trello: Organización del Sprint - EcoRoad](https://trello.com/invite/b/6ab0928cab1e6c824069d8ae/ATTI8217aefaf5493c7dc99f935bc7566209F12E82AE/sprint-ecoroad)

| US / TS / Task ID | Título | Descripción de Tarea | Estimación (Horas) | Integrante Asignado | Estado |
| :--- | :--- | :--- | :---: | :--- | :---: |
| **US001 / CC01** | Header y Navbar Responsivos | Maquetación y estilos responsive del encabezado y menú de navegación. | 4 | Pancorbo Amorós, Italo Raul | Done |
| **US001 / CC02** | Sección Hero & About Us | Maquetación visual de la sección principal y presentación de la empresa. | 4 | Pancorbo Amorós, Italo Raul | Done |
| **US002 / CC03** | Sección de Servicios y Producto | Maquetación de tarjetas informativas con las funcionalidades del SaaS. | 3 | Salcedo Muñoz, Andy Alfredo Hipolito | Done |
| **US003 / CC04** | Sección de Contacto | Maquetación de la sección informativa de canales de comunicación. | 2 | Taza Curay, Eduardo Miguel | Done |
| **US004 / CC05** | Formulario de Contacto UI | Desarrollo de la interfaz del formulario y validaciones en tiempo real. | 3 | Taza Curay, Eduardo Miguel | Done |
| **TS001 / CC06** | Footer & Enlaces Sociales | Maquetación del pie de página y enlaces a redes de la plataforma. | 2 | Roman Lopez, Miguel Angel Junior | Done |
| **TS001 / CC07** | Despliegue en GitHub Pages | Configuración del despliegue continuo desde la rama `main`. | 2 | Roman Lopez, Miguel Angel Junior | Done |
| **DOC01** | Informe Capítulo I | Introducción, problema, objetivos, justificación y restricciones. | 5 | Pancorbo Amorós, Italo Raul | Done |
| **DOC02** | Informe Capítulo II | Análisis del dominio, entrevistas, User Personas, Empathy Maps. | 6 | Salcedo Muñoz, Andy Alfredo Hipolito | Done |
| **DOC03** | Informe Capítulo III | Impact Mapping, User Stories y Product Backlog. | 8 | Guillen Chavez, Eduardo Martín / Taza Curay, Eduardo Miguel | Done |
| **DOC04** | Informe Capítulo IV | Arquitectura de Software, Domain-Driven Design y diagramas C4. | 6 | Roman Lopez, Miguel Angel Junior | Done |
| **DOC05** | Informe Capítulo V | Configuration Management, Sprint Planning 1 y evidencias de Sprint. | 5 | Guillen Chavez, Eduardo Martín | Done |

#### 5.2.1.4. Development Evidence for Sprint Review
<a id="5-2-1-4-development-evidence-for-sprint-review"></a>

En esta sección se presentan las evidencias correspondientes al desarrollo realizado durante el Sprint 1 del proyecto EcoRoad. Durante este Sprint, el equipo se enfocó en la implementación de la Landing Page, considerando la estructura visual, la navegación, la presentación de la propuesta de valor, los beneficios, las funcionalidades, los planes de suscripción, el equipo de trabajo y los elementos de contacto. Asimismo, se adaptó la interfaz a diferentes dispositivos, se incorporó un selector de idioma inglés/español y se publicó la Landing Page mediante GitHub Pages.

**Repository:** https://github.com/Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-LandingPage

**Deployed Landing Page:** https://aplicaciones-web-1asi0730-2620-8130.github.io/EcoRoad-LandingPage/

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-LandingPage | main | d4db12f | feat: implement EcoRoad landing page | Implementación inicial de la Landing Page de EcoRoad, incluyendo su estructura principal, navegación y secciones informativas. | 19/09/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-LandingPage | main | ea5e78f | fix: rename index file for GitHub Pages | Renombrado del archivo principal a `index.html` para su publicación en GitHub Pages. | 19/09/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-LandingPage | main | 910f5d4 | fix: improve EcoRoad footer layout | Mejora de la estructura del footer: módulos, marco regulatorio, información de contacto y enlaces adicionales. | 19/09/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-LandingPage | main | 51b5e02 | feat: add EcoRoad call to action section | Incorporación del call-to-action para solicitar demostraciones o contactar con especialistas. | 19/09/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-LandingPage | main | 2525e7f | feat: improve responsive design for mobile devices | Adaptación de la Landing Page para su correcta visualización en computadoras, tablets y dispositivos móviles. | 19/09/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-LandingPage | main | f37feac | feat: add English and Spanish language switcher | Incorporación del selector de idioma inglés/español (i18n). | 19/09/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-LandingPage | main | 0fb8717 | Add team member profiles | Incorporación de los perfiles de los integrantes del equipo. | 20/09/2026 |

#### 5.2.1.5. Execution Evidence for Sprint Review
<a id="5-2-1-5-execution-evidence-for-sprint-review"></a>

Durante el presente Sprint se logró implementar y desplegar una primera versión funcional de la Landing Page de EcoRoad, orientada a presentar la propuesta de valor de la solución, sus principales funcionalidades, beneficios y planes de suscripción.

La Landing Page fue desarrollada utilizando HTML, CSS y JavaScript, incorporando una estructura responsive que permite su correcta visualización tanto en computadoras como en dispositivos móviles. Asimismo, se implementaron diferentes componentes interactivos que mejoran la experiencia de navegación del usuario.

**Resumen de logros**

- **Implementación de la Landing Page:** se desarrolló una primera versión funcional de EcoRoad, presentando de manera clara su propuesta de valor orientada al monitoreo y la gestión ambiental en proyectos de infraestructura vial.
- **Presentación de soluciones y beneficios:** se incorporaron secciones que muestran las principales soluciones de monitoreo ambiental, así como beneficios relacionados con reducción de riesgos, automatización de auditorías y trazabilidad georreferenciada.
- **Presentación de funcionalidades y modelo SaaS:** se implementaron secciones para mostrar funcionalidades como dashboards georreferenciados, alertas ambientales, trazabilidad de evidencias y generación de reportes, además de los planes de suscripción de la plataforma.
- **Secciones de equipo y contacto:** se añadieron las secciones de presentación del equipo y call-to-action, permitiendo al usuario conocer a los integrantes del proyecto y acceder a opciones de contacto o solicitud de demostración.
- **Diseño responsive e internacionalización:** la Landing Page fue adaptada para computadoras, tablets y smartphones, e incorpora un selector de idioma que permite alternar el contenido principal entre inglés y español.
- **Despliegue mediante GitHub Pages:** la solución fue publicada en un entorno web público, permitiendo validar su funcionamiento desde distintos dispositivos.

Video de demostración y navegación: [Link](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241d483_upc_edu_pe/IQAkn3u2kvFiTqMHYbNb0IjtAX7jKxhOE-uMBPIxo2_Q5Ys?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Aga9p0)

Screenshot de la implementación:

<img src="../assets/images/chapter5/Landing page .png" alt="Landing Page EcoRoad - Sprint 1">

#### 5.2.1.6. Services Documentation Evidence for Sprint Review
<a id="5-2-1-6-services-documentation-evidence-for-sprint-review"></a>

En este Sprint no se desarrollaron endpoints REST ni Web Services propios, debido a que el alcance estuvo enfocado en la implementación del Landing Page con HTML, CSS y JavaScript. Por ello, no existe documentación OpenAPI asociada a este Sprint. Se registra a continuación el recurso publicado y el repositorio que contiene su código fuente.

| Recurso | Acción implementada | HTTP | URL | Repositorio |
| :--- | :--- | :---: | :--- | :--- |
| Landing Page | Vista inicial y navegación de EcoRoad | GET | https://aplicaciones-web-1asi0730-2620-8130.github.io/EcoRoad-LandingPage/ | https://github.com/Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-LandingPage |

#### 5.2.1.7. Software Deployment Evidence for Sprint Review
<a id="5-2-1-7-software-deployment-evidence-for-sprint-review"></a>

Durante el Sprint 1 el despliegue se centró en la publicación del Landing Page como sitio web estático en GitHub Pages. Las actividades realizadas fueron:

1. **Creación del repositorio** `EcoRoad-LandingPage` dentro de la organización pública `Aplicaciones-Web-1ASI0730-2620-8130`.
2. **Preparación de la estructura del proyecto:** el archivo principal se renombró a `index.html` (commit `ea5e78f`) para que GitHub Pages lo reconozca como página de inicio.
3. **Configuración de GitHub Pages:** en **Settings > Pages** se seleccionó como origen la rama `main` y la carpeta `/ (root)`.
4. **Verificación del despliegue:** se comprobó el acceso al sitio publicado en https://aplicaciones-web-1asi0730-2620-8130.github.io/EcoRoad-LandingPage/ desde navegadores de escritorio y móviles.



#### 5.2.1.8. Team Collaboration Insights during Sprint
<a id="5-2-1-8-team-collaboration-insights-during-sprint"></a>

Durante el Sprint 1 el trabajo de implementación del Landing Page y de elaboración del informe se distribuyó entre los integrantes según la matriz de Aspect Leaders and Collaborators. La integración de los aportes al informe se realizó mediante Pull Requests desde las ramas de cada capítulo hacia la rama `develop`, siguiendo GitFlow, y la coordinación técnica se mantuvo a través de Discord y WhatsApp. A continuación se presentan los analíticos de colaboración de GitHub.

**Analíticos de GitHub — Report**

![commits-report](/assets/images/commits-report.jpeg)

**Analíticos de GitHub — Landing Page**

![commits-landing](/assets/images/commits-landing.jpeg)

| Integrante | Usuario GitHub | Commits (Report) |
|---|---|---|
| Guillen Chavez, Eduardo Martín | Eduardox30-wq | 9 |
| Pancorbo Amorós, Italo Raul | pancorboitalo-design | 66 |
| Roman Lopez, Miguel Angel Junior | MiguelRomn | 0 |
| Taza Curay, Eduardo Miguel | Edutaza10 | 11 |
| Salcedo Muñoz, Andy Alfredo Hipolito | Andy777sdw | 11 |

### 5.2.2. Sprint 2
<a id="5-2-2-sprint-2"></a>

#### 5.2.2.1. Sprint Planning 2
<a id="5-2-2-1-sprint-planning-2"></a>

El Sprint 2 se planificó con el propósito de implementar y desplegar la primera versión de la Frontend Web Application de EcoRoad, cubriendo los ocho bounded contexts del dominio, y de actualizar el Landing Page para que su call-to-action dirija a la Web Application desplegada. A continuación se resume la reunión de Sprint Planning.

| Sprint # | Sprint 2 |
| :--- | :--- |
| **Sprint Planning Background** | |
| Date | 2026-10-08 |
| Time | 08:00 PM |
| Location | Reunión virtual vía Discord |
| Prepared By | Pancorbo Amorós, Italo Raul |
| Attendees | Taza Curay, Eduardo Miguel / Roman Lopez, Miguel Angel Junior / Guillen Chavez, Eduardo Martín / Salcedo Muñoz, Andy Alfredo Hipolito / Pancorbo Amorós, Italo Raul |
| Sprint 1 Review Summary | Durante el Sprint 1 se entregó la Landing Page completa y responsive de EcoRoad desplegada en GitHub Pages, con selector de idioma inglés/español, junto con la documentación técnica de los Capítulos I al V del informe. |
| Sprint 1 Retrospective Summary | El equipo mantuvo una sólida coordinación. Se identificó la necesidad de estandarizar las convenciones de arquitectura en Vue, definir una estructura uniforme por bounded context (domain, application, infrastructure, presentation), organizar la API simulada y sus relaciones de datos, y unificar el flujo GitFlow mediante nombres de ramas estandarizados por bounded context. |
| **Sprint Goal & User Stories** | |
| Sprint 2 Goal | Our focus is on delivering the first version of the EcoRoad Web Application, so that road construction and road maintenance companies can register their road projects, deploy monitoring points and IoT sensors, follow environmental indicators and alerts, manage incidents until their closure and generate compliance reports. We believe it delivers centralized and traceable visibility of environmental compliance to environmental engineers, site directors and project managers of both target segments. This will be confirmed when a user, coming from the Landing Page call-to-action, signs in to the deployed Web Application, registers a road project with its sections, reviews the environmental dashboard and the generated alerts, takes an incident from "Pendiente" to "Cerrada" with registered evidence, and generates a compliance report for a selected period. |
| Sprint 2 Velocity | 75 Story Points |
| Sum of Story Points | 72 Story Points |

#### 5.2.2.2. Aspect Leaders and Collaborators
<a id="5-2-2-2-aspect-leaders-and-collaborators"></a>

Para el Sprint 2, los aspectos de trabajo corresponden a los ocho bounded contexts implementados en la Frontend Web Application, más la actualización y el despliegue del Landing Page y de la Web Application. Cada aspecto cuenta con un líder responsable y colaboradores de apoyo.

| Team Member | GitHub Username | Commercial & Subscription | IAM | Project & Road Site | Monitoring Asset & Deployment | Environmental Monitoring | Alerting & Risk Evaluation | Incident & Remediation | Compliance & Reporting | Landing Page & Deployment |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Taza Curay, Eduardo Miguel | Edutaza10 | | | L | L | | | | C | |
| Roman Lopez, Miguel Angel Junior | MiguelRomn | L | L | | | | | C | | C |
| Guillen Chavez, Eduardo Martín | Eduardox30-wq | | | | C | L | L | | | |
| Salcedo Muñoz, Andy Alfredo Hipolito | Andy777sdw | | C | | L | | | L | | |
| Pancorbo Amorós, Italo Raul | pancorboitalo-design | C | | L | | C | | | L | L |

*L = Leader | C = Collaborator*

#### 5.2.2.3. Sprint Backlog 2
<a id="5-2-2-3-sprint-backlog-2"></a>

El objetivo principal de este Sprint es implementar y desplegar la primera versión de la Frontend Web Application de EcoRoad con Vue 3 y PrimeVue, consumiendo una Fake API que simula los futuros Web Services, y actualizar el Landing Page para redirigir a la aplicación desplegada.



| Sprint # | Sprint 2 | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- | :---: |
| **Story Id** | **Story Title** | **Task Id** | **Task Title** | **Task Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| US27 | CTA Segmento Constructoras Viales | T2-01 | Enlace de CTA hacia la Web Application | Actualizar los call-to-action del Landing Page para redirigir al inicio de sesión de la Web Application desplegada. | 1 | Pancorbo Amorós, Italo Raul | Done |
| US28 | CTA Segmento Mantenimiento Vial | T2-02 | Redirección al portafolio tras autenticación | Configurar la redirección del visitante hacia la vista de proyectos después de iniciar sesión. | 1 | Pancorbo Amorós, Italo Raul | Done |
| US01 | Autenticación de Usuarios | T2-03 | Vista de inicio de sesión | Implementar la vista de inicio de sesión, la sesión de usuario y la protección de rutas. | 4 | Salcedo Muñoz, Andy Alfredo Hipolito | Done |
| US25 | Registro de Colaboradores y Asignación de Permisos | T2-04 | Gestión de colaboradores | Implementar la vista de colaboradores con invitación, asignación de rol y permisos. | 4 | Salcedo Muñoz, Andy Alfredo Hipolito | Done |
| US26 | Restricción de Acceso según Permisos Asignados | T2-05 | Vista de acceso denegado y guardas de ruta | Restringir el acceso a vistas según los permisos del colaborador e implementar la vista de acceso denegado. | 3 | Salcedo Muñoz, Andy Alfredo Hipolito | Done |
| US30 | Creación de Proyecto Vial | T2-06 | Registro de proyectos viales | Implementar el formulario de registro de proyecto vial con validación de campos obligatorios. | 4 | Pancorbo Amorós, Italo Raul | Done |
| US30 | Creación de Proyecto Vial | T2-07 | Gestión de tramos y frentes de trabajo | Implementar el alta, edición y eliminación de tramos y frentes de trabajo de un proyecto. | 4 | Pancorbo Amorós, Italo Raul | Done |
| US11 | Visualización General de Proyectos | T2-08 | Listado de proyectos | Implementar la vista de listado de proyectos con estado ambiental, sensores, alertas e incidencias. | 3 | Pancorbo Amorós, Italo Raul | Done |
| US12 | Consulta de Resumen de un Proyecto | T2-09 | Detalle de proyecto | Implementar la vista de detalle de un proyecto con sus tramos. | 2 | Pancorbo Amorós, Italo Raul | Done |
| US33 | Asociación de Sensores IoT a Puntos de Monitoreo | T2-10 | Puntos de monitoreo y asignación de sensores | Implementar el registro de puntos de monitoreo geolocalizados y la asignación, calibración y activación de sensores. | 5 | Guillen Chavez, Eduardo Martín | Done |
| US10 | Consulta de Estado y Ubicación de Sensores IoT | T2-11 | Inventario de sensores | Implementar el inventario de sensores con filtros por proyecto, estado y búsqueda. | 3 | Guillen Chavez, Eduardo Martín | Done |
| US09 | Monitoreo de Mediciones en Tiempo Real | T2-12 | Lecturas actuales por tramo | Mostrar las lecturas actuales de los sensores y el estado ambiental por tramo. | 4 | Pancorbo Amorós, Italo Raul | Done |
| US13 | Consulta del Dashboard Ambiental de un Proyecto | T2-13 | Dashboard ambiental e histórico | Implementar el dashboard ambiental del proyecto y el gráfico histórico de indicadores. | 5 | Pancorbo Amorós, Italo Raul | Done |
| US15 | Consulta del Nivel de Riesgo de un Indicador | T2-14 | Evaluación de riesgo | Clasificar las mediciones en óptimo, advertencia o crítico según los umbrales configurados. | 3 | Guillen Chavez, Eduardo Martín | Done |
| US16 | Consulta de Alertas Generadas | T2-15 | Bandeja de alertas | Implementar la bandeja de alertas con filtros, detalle y registro de atención (acknowledgment). | 4 | Guillen Chavez, Eduardo Martín | Done |
| US18 | Registro de Incidencia Ambiental | T2-16 | Apertura de incidencias | Implementar la apertura de una incidencia a partir de una alerta. | 3 | Roman Lopez, Miguel Angel Junior | Done |
| US19 | Asignación de Responsable de Incidencia | T2-17 | Asignación de responsable | Permitir asignar un colaborador responsable a una incidencia. | 2 | Roman Lopez, Miguel Angel Junior | Done |
| US20 | Registro de Acción Correctiva | T2-18 | Registro de acciones correctivas | Permitir registrar acciones correctivas sobre una incidencia en proceso. | 2 | Roman Lopez, Miguel Angel Junior | Done |
| US22 | Registro de Evidencia de Campo | T2-19 | Registro de evidencias | Permitir registrar evidencias con nota y archivo adjunto. | 3 | Roman Lopez, Miguel Angel Junior | Done |
| US21 | Actualización de Estado de Incidencia | T2-20 | Tablero de ciclo de vida de incidencias | Implementar el tablero de incidencias con resolución y cierre formal, validando acción y evidencia. | 4 | Roman Lopez, Miguel Angel Junior | Done |
| US24 | Generación de Reporte Ambiental | T2-21 | Configuración y vista previa de reportes | Implementar la configuración del reporte por proyecto, periodo y secciones, con vista previa. | 4 | Taza Curay, Eduardo Miguel | Done |
| US23 | Consulta del Historial Ambiental de un Proyecto | T2-22 | Historial de reportes generados | Implementar la generación del reporte y el historial de reportes del proyecto. | 3 | Taza Curay, Eduardo Miguel | Done |
| — | Commercial and Subscription Management | T2-23 | Registro de empresa y suscripción | Implementar el registro de la cuenta de empresa y la selección y activación del plan de suscripción. | 5 | Pancorbo Amorós, Italo Raul | Done |
| — | Despliegue | T2-24 | Despliegue en Vercel | Configurar `vercel.json`, la función serverless de la Fake API y el despliegue de la Web Application. | 4 | Roman Lopez, Miguel Angel Junior | Done |
| — | Informe | T2-25 | Informe: Capítulo V – Sprint 2 | Documentar el Sprint 2 en el informe del proyecto. | 4 | Taza Curay, Eduardo Miguel / Pancorbo Amorós, Italo Raul | Done |

#### 5.2.2.4. Development Evidence for Sprint Review
<a id="5-2-2-4-development-evidence-for-sprint-review"></a>

Durante el Sprint 2 el equipo implementó la primera versión de la Frontend Web Application de EcoRoad con Vue 3, Vue Router y PrimeVue. El código se organizó por bounded context, cada uno con sus capas `domain`, `application`, `infrastructure` y `presentation`, y se desarrolló en una rama `ft-<Bounded-Context>` por contexto, integrada a `develop` mediante Pull Requests. Cada contexto consume una Fake API en Node.js que simula los futuros Web Services. Además, se actualizó el Landing Page para que su call-to-action de inicio de sesión dirija a la Web Application desplegada.

**Repositorio Frontend Web Application:** https://github.com/Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd

**Repositorio Landing Page:** https://github.com/Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-LandingPage

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | develop | cb4a256 | Initial commit | Creación del repositorio de la Web Application. | 08/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Commercial-and-Subscription-Management | 7b825b6 | feat(commercial): scaffold company registration and subscription demo | Estructura inicial del registro de empresa y de la suscripción. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Commercial-and-Subscription-Management | 708084c | feat(commercial): scaffold company registration and subscription demo | Vistas de registro de empresa y de planes de suscripción. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Commercial-and-Subscription-Management | 1537151 | feat(commercial): integrate fake API for subscription flows | Integración de los flujos de suscripción con la Fake API. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Project-and-Road-Site-Management | a9e3024 | feat(projects): add road project listing and registration | Listado y registro de proyectos viales. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Project-and-Road-Site-Management | da8d9b5 | fix(projects): set projects as default route. | Vista de proyectos como ruta por defecto. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Project-and-Road-Site-Management | b423996 | feat(projects): manage road sections and work fronts | Gestión de tramos y frentes de trabajo. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Environmental-Monitoring | 44fd045 | wip: preserve project API and environmental monitoring | Integración de la API de proyectos con el monitoreo ambiental. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Environmental-Monitoring | 1e71d66 | feat(monitoring): connect environmental views to fake api | Dashboard ambiental e histórico de indicadores conectados a la Fake API. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Alerting-and-Risk-Evaluation | a8d5031 | feat(alerting): add risk evaluation and alert inbox | Evaluación de riesgo y bandeja de alertas. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Alerting-and-Risk-Evaluation | fa92cd6 | feat(alerting): connect alert inbox and acknowledgments to fake API | Bandeja de alertas y registro de atención conectados a la Fake API. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Monitoring-Asset-and-Deployment | 313ab8c | feat(assets): implement monitoring asset and deployment context | Puntos de monitoreo, inventario, asignación, calibración y activación de sensores. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Compliance-and-Reporting | ed65bd7 | feat(compliance): add report configuration and preview | Configuración y vista previa de reportes ambientales. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Compliance-and-Reporting | 7536be3 | feat(compliance): integrate fake API for report generation and history | Generación e historial de reportes con la Fake API. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Identity-and-Access-Management-(IAM) | 4d3920a | add collaborator access model and management UI | Modelo de acceso de colaboradores y vista de gestión. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Identity-and-Access-Management-(IAM) | e415434 | feat(iam): completar autenticación y gestión de accesos con fake API | Autenticación y gestión de accesos conectadas a la Fake API. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Incident-and-Remediation-Management | 1d2864b | feat(incidents): add incident lifecycle and remediation board | Ciclo de vida de incidencias y tablero de remediación. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | ft-Incident-and-Remediation-Management | 269161f | feat(incidents): connect remediation workflow to fake API | Flujo de remediación conectado a la Fake API. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | develop | 6da08f2 | feat(develop): add vercel.json for deploy | Configuración de despliegue en Vercel. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | develop | 99ae049 | fix(deploy): resolve merge errors in router and fake API | Corrección de errores de integración en el router y la Fake API. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd | develop | 4039d15 | fix(deploy): serve demo API and authentication on Vercel | Publicación de la Fake API y la autenticación como función serverless en Vercel. | 09/10/2026 |
| Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-LandingPage | main | 24d6680 | feat(landing): link sign-in to deployed frontend | Enlace del call-to-action de inicio de sesión hacia la Web Application desplegada. | 09/10/2026 |

#### 5.2.2.5. Execution Evidence for Sprint Review
<a id="5-2-2-5-execution-evidence-for-sprint-review"></a>

En el Sprint 2 se logró desplegar la primera versión de la Frontend Web Application de EcoRoad en https://ecoroad-frontend-ddli-peach.vercel.app/, accesible desde el call-to-action del Landing Page. Las vistas implementadas por bounded context son:

| Bounded Context | Vistas implementadas | Ruta |
| :--- | :--- | :--- |
| Identity and Access Management | Inicio de sesión, gestión de colaboradores, acceso denegado | `/iam/login`, `/iam/collaborators`, `/iam/forbidden` |
| Commercial and Subscription Management | Registro de empresa, planes y suscripción | `/commercial/...` |
| Project and Road Site Management | Listado de proyectos, nuevo proyecto, detalle de proyecto con tramos y frentes | `/projects`, `/projects/new`, `/projects/:id` |
| Monitoring Asset and Deployment | Puntos de monitoreo e inventario de sensores | `/assets/...` |
| Environmental Monitoring | Dashboard ambiental e histórico de indicadores | `/monitoring/...` |
| Alerting and Risk Evaluation | Bandeja de alertas con detalle y atención | `/alerts` |
| Incident and Remediation Management | Tablero de incidencias con asignación, acciones, evidencias, resolución y cierre | `/incidents` |
| Compliance and Reporting | Configuración, vista previa e historial de reportes | `/compliance/...` |

![EvidenciaFront](/assets/images/EvidenciaWeb1.jpeg)

![EvidenciaFront](/assets/images/EvidenciaWeb2.jpeg)

![EvidenciaFront](/assets/images/EvidenciaWeb3.jpeg)

![EvidenciaFront](/assets/images/EvidenciaWeb4.jpeg)

Video de evidencia:

https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241d483_upc_edu_pe/IQBKnDlvgrUBTrm0ubp8ziwsAXeVyuD1lsqVZ1qMBecqAkw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=rMrp5C

#### 5.2.2.6. Services Documentation Evidence for Sprint Review
<a id="5-2-2-6-services-documentation-evidence-for-sprint-review"></a>

En el Sprint 2 todavía no se implementaron los Web Services en ASP.NET Core, por lo que no existe documentación OpenAPI desplegada. Para permitir la integración de la Web Application, el equipo definió contratos HTTP provisionales por bounded context (carpeta `docs/` del repositorio `EcoRoad-FrontEnd`) y los implementó en una Fake API en Node.js, publicada como función serverless en Vercel bajo la ruta `/api`. Estos contratos sirven de base para los endpoints que se implementarán en ASP.NET Core en el Sprint 3.

**URL base:** `https://ecoroad-frontend-ddli-peach.vercel.app/api` — **Repositorio:** https://github.com/Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd

Las respuestas exitosas devuelven el recurso en JSON; los errores devuelven `{ code, message, errors? }` con el código HTTP correspondiente (por ejemplo 403 `SUBSCRIPTION_REQUIRED`, 404 `NOT_FOUND`, 409 conflicto de estado, 422 validación).

| Bounded Context | HTTP | Endpoint | Parámetros / Body | Response |
| :--- | :---: | :--- | :--- | :--- |
| IAM | POST | `/api/iam/sessions` | Credenciales del usuario | Token de sesión y datos del usuario |
| IAM | GET | `/api/iam/sessions/current` | — | Usuario de la sesión actual |
| IAM | GET | `/api/iam/users` | — | Colaboradores de la empresa |
| IAM | POST | `/api/iam/invitations` | Datos del colaborador | Colaborador invitado |
| IAM | PUT | `/api/iam/users/{id}/role` | `{ roleId }` | Colaborador con rol actualizado |
| IAM | PUT | `/api/iam/users/{id}/permissions` | Permisos | Colaborador con permisos actualizados |
| IAM | POST | `/api/iam/users/{id}/grant` · `/revoke` | — | Colaborador con acceso habilitado o revocado |
| Commercial | POST | `/api/company-accounts` | Razón social, RUC, tipo de empresa, contacto administrador | Identificador de la empresa |
| Commercial | GET | `/api/company-accounts/{companyId}/subscription` | — | Plan, estado, fecha de activación y vencimiento |
| Commercial | PUT | `/api/company-accounts/{companyId}/subscription/plan` | `{ planId: "base" \| "professional" \| "enterprise" }` | Suscripción con el plan seleccionado |
| Commercial | POST | `/api/company-accounts/{companyId}/subscription/activation-requests` | — | Solicitud de activación |
| Projects | GET | `/api/projects` | — | Lista de proyectos de la empresa |
| Projects | POST | `/api/projects` | Datos del proyecto | Proyecto creado (201) |
| Projects | GET | `/api/projects/{projectId}` | — | Proyecto con sus tramos |
| Projects | POST | `/api/projects/{projectId}/sections` | Datos del tramo | Tramo creado (201) |
| Projects | PUT · DELETE | `/api/projects/{projectId}/sections/{sectionId}` | Datos del tramo (PUT) | Tramo actualizado · `{ "deleted": true }` |
| Assets | GET | `/api/assets/points?projectId=` | `projectId` opcional | Puntos de monitoreo |
| Assets | POST | `/api/assets/points` | `{ projectId, sectionId, name, pk, latitude, longitude }` | Punto creado |
| Assets | GET | `/api/assets/sensors?projectId=&status=&search=` | Filtros opcionales | Inventario de sensores |
| Assets | POST | `/api/assets/sensors` | `{ name, serialNumber, type }` | Sensor registrado |
| Assets | POST | `/api/assets/sensors/{id}/assignment` · `/calibration` · `/activation` | `{ pointId }` · `{ validUntil }` · — | Sensor actualizado |
| Monitoring | GET | `/api/monitoring/projects/{projectId}/dashboard` | — | Indicadores, lecturas actuales y estado por tramo |
| Monitoring | GET | `/api/monitoring/projects/{projectId}/history?sectionId=&parameterId=&from=&to=` | Tramo, parámetro y rango de fechas | Lecturas históricas filtradas |
| Alerting | GET | `/api/alerts?projectId=&risk=&status=&search=` | Filtros opcionales | Alertas de la empresa |
| Alerting | GET | `/api/alerts/{id}` | — | Detalle de la alerta |
| Alerting | POST | `/api/alerts/{id}/acknowledgments` | `{ acknowledgedBy }` | Alerta atendida |
| Incidents | GET | `/api/incidents?status=&projectId=&search=` | Filtros opcionales | Incidencias de la empresa |
| Incidents | POST | `/api/incidents` | `{ alertId, description }` | Incidencia creada |
| Incidents | POST | `/api/incidents/{id}/assignment` | `{ userId }` | Incidencia con responsable |
| Incidents | POST | `/api/incidents/{id}/actions` | `{ description }` | Incidencia con acción correctiva |
| Incidents | POST | `/api/incidents/{id}/evidence` | `{ note, attachment? }` | Incidencia con evidencia |
| Incidents | POST | `/api/incidents/{id}/resolution` · `/closure` | — | Incidencia resuelta · cerrada |
| Compliance | POST | `/api/compliance/previews` | `{ projectId, from, to, sections }` | Consolidación para vista previa |
| Compliance | POST | `/api/compliance/reports` | `{ projectId, from, to, sections }` | Reporte generado (201) |
| Compliance | GET | `/api/compliance/reports?projectId=` | `projectId` | Reportes generados del proyecto |

**Commits relacionados con los contratos y la Fake API:** `1537151`, `44fd045`, `1e71d66`, `fa92cd6`, `313ab8c`, `7536be3`, `e415434`, `269161f`, `4039d15`.

#### 5.2.2.7. Software Deployment Evidence for Sprint Review
<a id="5-2-2-7-software-deployment-evidence-for-sprint-review"></a>

Durante el Sprint 2 se realizó el primer despliegue de la Frontend Web Application en Vercel y se publicó una nueva versión del Landing Page en GitHub Pages. Las actividades realizadas fueron:

1. **Importación del repositorio en Vercel:** desde la cuenta de Vercel del equipo se creó un nuevo proyecto importando el repositorio `Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd`, con el nombre `ecoroad-frontend`.

![deploy-evidence-1](/assets/images/DeployEvidence1.jpeg)

2. **Configuración del despliegue:** se agregó el archivo `vercel.json` (commit `6da08f2`) con las reglas de *rewrite* para la SPA y para la Fake API como función serverless (`api/index.js`), y se corrigieron los errores de integración del router y de la API (commits `99ae049` y `4039d15`).

![deploy-evidence-2](/assets/images/DeployEvidence2.jpeg)

3. **Verificación del despliegue:** Vercel muestra el despliegue en estado *Ready* desde la rama `main`, publicado en https://ecoroad-frontend-ddli-peach.vercel.app/

![deploy-evidence-3](/assets/images/DeployEvidence3.jpeg)

4. **Nueva versión del Landing Page:** se publicó en GitHub Pages el commit `24d6680`, que enlaza el call-to-action de inicio de sesión con la Web Application desplegada.

#### 5.2.2.8. Team Collaboration Insights during Sprint
<a id="5-2-2-8-team-collaboration-insights-during-sprint"></a>

Durante el Sprint 2 cada integrante implementó al menos un bounded context de la Web Application en su propia rama `ft-<Bounded-Context>`. Las ramas se integraron a `develop` mediante Pull Requests revisados por el Team Leader, y los conflictos de integración del router y de la Fake API se resolvieron antes del despliegue en Vercel. La coordinación se realizó en sesiones por Discord y mensajes por WhatsApp. La siguiente tabla resume la contribución por integrante en el repositorio de la Web Application según GitHub (incluye los commits de merge de Pull Requests).

| Integrante | Usuario GitHub | Bounded Context implementado | Commits (FrontEnd) |
|---|---|---|---|
| Pancorbo Amorós, Italo Raul | pancorboitalo-design | Commercial & Subscription, Project & Road Site, Environmental Monitoring, Landing Page | 22 |
| Roman Lopez, Miguel Angel Junior | MiguelRomn | Incident & Remediation, despliegue en Vercel | 5 |
| Guillen Chavez, Eduardo Martín | Eduardox30-wq | Alerting & Risk Evaluation, Monitoring Asset & Deployment | 3 |
| Salcedo Muñoz, Andy Alfredo Hipolito | Andy777sdw | Identity and Access Management | 2 |
| Taza Curay, Eduardo Miguel | Edutaza10 | Compliance & Reporting | 2 |

![insights front](/assets/images/InsightsFront.jpeg)

### 5.2.3. Sprint 3
<a id="5-2-3-sprint-3"></a>

#### 5.2.3.1. Sprint Planning 3
<a id="5-2-3-1-sprint-planning-3"></a>

El Sprint 3 se orientó a reemplazar la API simulada del Sprint 2 por servicios reales, persistir la información en MySQL y publicar una versión integrada de EcoRoad. El objetivo verificable fue recorrer desde la Landing Page el registro de empresa, el inicio de sesión y la gestión de un proyecto vial con monitoreo, alertas, incidencias y reportes, conservando los datos entre sesiones.

| Sprint # | Sprint 3 |
|:---|:---|
| **Sprint Planning Background** | Reunión informada por el organizador y reconstrucción técnica a partir de los repositorios. |
| Date | 13/10/2026 |
| Time | 08:00 PM |
| Location | Reunión virtual por Discord |
| Prepared By | Pancorbo Amorós, Italo Raul |
| Attendees | Taza Curay, Eduardo Miguel / Roman Lopez, Miguel Angel Junior / Guillen Chavez, Eduardo Martín / Salcedo Muñoz, Andy Alfredo Hipolito / Pancorbo Amorós, Italo Raul |
| Sprint 2 Review Summary | Se entregó una aplicación Vue con los ocho bounded contexts conectados a una Fake API en Vercel y una Landing Page enlazada al inicio de sesión. |
| Sprint 2 Retrospective Summary | `[pendiente de acta; no se atribuyen acuerdos no documentados]` |
| **Sprint Goal & User Stories** | |
| Sprint 3 Goal | Completar las actividades asignadas al backend para los ocho bounded contexts, integrar la Web Application con ASP.NET Core y MySQL, publicar la solución y comprobar el flujo de una empresa de demostración. |
| Criterio de revisión | Recorrido Landing Page → registro o inicio de sesión → proyecto y tramo → monitoreo, alertas e incidencias → reporte; verificación de endpoints en Scalar y despliegues en Railway. |
| Sprint 3 Velocity / Sum of Story Points | `[pendiente del tablero; no se calculan Story Points a partir de commits]` |

Como punto de partida técnico, la revisión del Sprint 2 dejó interfaces y contratos HTTP simulados. El trabajo del Sprint 3 incluyó persistencia real, adaptación de contratos entre frontend y backend, despliegue de los servicios y verificación del flujo público. Según el organizador, todas las actividades asignadas al backend se completaron. Las estimaciones y el acuerdo de retrospectiva siguen pendientes del tablero o acta.

#### 5.2.3.2. Aspect Leaders and Collaborators
<a id="5-2-3-2-aspect-leaders-and-collaborators"></a>

Al igual que en el capítulo de referencia, la tabla cruza integrantes con aspectos y utiliza `L` y `C`. Para EcoRoad, las letras **se infieren de los commits**: `L` indica la implementación principal y `C` una integración o corrección comprobable. La tabla no pretende documentar cargos acordados en una reunión.

| Team Member | GitHub Username | Backend Base | Commercial | IAM | Projects | Assets | Monitoring | Alerting | Incidents | Compliance | Frontend Integration | Deployment & Landing |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Roman Lopez, Miguel Angel Junior | *MiguelRomn* | L | | L | | L | L | | L | | C | |
| Guillen Chavez, Eduardo Martín | *Eduardox30-wq* | | L | | L | | | C | | C | | C |
| Pancorbo Amorós, Italo Raul | *pancorboitalo-design / italopancor* | C | L | C | L | C | C | C | C | C | L | L |
| Taza Curay, Eduardo Miguel | *Edutaza10* | | | | | | | | | L | | |
| Salcedo Muñoz, Andy Alfredo Hipolito | *Andy777sdw* (perfil: AndyChensi; firma Git: Andy) | | | | | | | L | | | | |

*L = líder técnico según commits; C = colaborador en integración o corrección según commits.*

Las dos `L` de Commercial y Projects distinguen la implementación en rama de Italo de la integración posterior de Eduardo (`ead7ae1`, `08beacd`, `8566fb7`, `10b2615`). En Alerting se registran la implementación de Andy (`dea462d`, `2d56059`), trabajo inicial de Italo (`786238b`) e integración de Eduardo (`649bdeb`). En Compliance, Taza desarrolló el contexto en su rama (`5374cb5`, `7dbdd54`) y Eduardo lo integró (`e882b34`). Miguel aportó también correcciones de tooling del frontend (`a2740af`). La `C` de Eduardo en Deployment corresponde a Scalar (`e6f4f9b`); no demuestra que configuró Railway. La captura de perfil facilitada por el equipo identifica a Andy con el usuario de GitHub `Andy777sdw` y el nombre visible `AndyChensi`; la firma `Andy` se agrupa bajo ese usuario. La firma `italopancor` se vincula con Italo por el contexto de los repositorios. Los recuentos de commits no representan una evaluación de desempeño individual.

#### 5.2.3.3. Sprint Backlog 3
<a id="5-2-3-3-sprint-backlog-3"></a>

El backlog vincula las tareas terminadas con las historias de usuario de EcoRoad del capítulo 3. Los códigos `T3-*` organizan esta sección del informe y no se presentan como identificadores de Trello. En la captura del tablero facilitada por el organizador se observan **13 tarjetas en Done** y ninguna en To do, In Process o To Review; los títulos visibles corresponden a las tareas de la tabla. Las horas de cada tarea quedan por cotejar con las tarjetas, pues la captura no muestra estimaciones y los Story Points de las historias no equivalen a horas. El organizador confirmó que las actividades asignadas al backend se completaron. El estado «Verificado en UI» añade evidencia visual de la aplicación publicada; «Completado» se sustenta en los commits y el código integrado. Una historia relacionada con una tarea no implica que todos sus escenarios de aceptación hayan sido validados.

| Story Id | Story Title | Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status |
|:---|:---|:---|:---|:---|:---|:---|:---|
| US43 | CRUD de Proyectos Viales vía API | T3-01 | Base de servicios y persistencia | Preparar la solución .NET, los contextos de datos, repositorios y conexión MySQL que sostienen la API; commits `9bf11f6`, `4f90b64`, `5a52832`. | Por estimar | Roman Lopez, Miguel Angel Junior | Completado |
| US01 / US25 / US26 / US41 / US49 | Autenticación de Usuarios; Registro de Colaboradores y Asignación de Permisos; Restricción de Acceso según Permisos Asignados; Emisión de Tokens JWT y Permisos por Nivel de Acceso; Cifrado de Contraseñas | T3-02 | API de identidad y acceso | Implementar registro, sesiones, colaboradores, permisos y persistencia del contexto; commits `f996f76`, `a233b60`, `b45ee78`. | Por estimar | Roman Lopez, Miguel Angel Junior | Completado |
| US10 / US33 / US34 | Consulta de Estado y Ubicación de Sensores IoT; Asociación de Sensores IoT a Puntos de Monitoreo; Edición de Ubicación y Umbrales de un Sensor IoT | T3-03 | API de activos y sensores | Implementar puntos, sensores, asignación, calibración y activación; commits `abf4721`, `5f8f413`. | Por estimar | Roman Lopez, Miguel Angel Junior | Completado |
| US09 / US13 / US14 / US15 / US51 | Monitoreo de Mediciones en Tiempo Real; Consulta del Dashboard Ambiental de un Proyecto; Consulta de Evolución Histórica de un Indicador; Consulta del Nivel de Riesgo de un Indicador; Configuración de Umbrales por Normativa Aplicable | T3-04 | API de monitoreo ambiental | Registrar mediciones, configurar perfiles de umbral y consultar dashboard e historial; corrección de persistencia MySQL `d627226`. | Por estimar | Roman Lopez, Miguel Angel Junior; Pancorbo Amorós, Italo Raul | Completado |
| US18 / US19 / US20 / US21 / US22 / US36 | Registro de Incidencia Ambiental; Asignación de Responsable de Incidencia; Registro de Acción Correctiva; Actualización de Estado de Incidencia; Registro de Evidencia de Campo; Comunicación y Trazabilidad en Incidencia | T3-05 | API de incidencias y remediación | Implementar apertura, asignación, acciones correctivas, evidencias, resolución y cierre; commits `c0a7e0d`, `2012d74`, `d32e7ff`, `7871af1`. | Por estimar | Roman Lopez, Miguel Angel Junior | Completado |
| US06 / US35 / US52 | Comparación de Planes de Suscripción; Gestión de Suscripción y Alquiler de Dispositivos IoT; Validación de Cuotas por Plan de Suscripción | T3-06 | API de cuenta empresarial y suscripción | Implementar el registro de empresa y el ciclo de suscripción, incluida su persistencia; desarrollo inicial `ead7ae1`, `c561342` e integración `8566fb7`, `8068edc`. | Por estimar | Pancorbo Amorós, Italo Raul; Guillen Chavez, Eduardo Martín | Verificado en UI |
| US11 / US12 / US30 / US43 | Visualización General de Proyectos; Consulta de Resumen de un Proyecto; Creación de Proyecto Vial; CRUD de Proyectos Viales vía API | T3-07 | API de proyectos y tramos | Implementar alta y consulta de proyectos, tramos y frentes, y compatibilidad del ID de empresa; commits `08beacd`, `d56d160`, `10b2615`, `1ea7d7b`, `95d452b`. | Por estimar | Pancorbo Amorós, Italo Raul; Guillen Chavez, Eduardo Martín | Verificado en UI |
| US16 / US17 / US45 | Consulta de Alertas Generadas; Notificación de Alertas Críticas; Motor de Comparación de Umbrales Normativos | T3-08 | API de reglas y alertas | Implementar reglas, evaluación de riesgo, alertas y migración; desarrollo en ramas `dea462d`, `2d56059`, `786238b` e integración `649bdeb`, `a7c0f42`. | Por estimar | Salcedo Muñoz, Andy Alfredo Hipolito; Pancorbo Amorós, Italo Raul; Guillen Chavez, Eduardo Martín | Completado |
| US24 / US53 / US54 | Generación de Reporte Ambiental; Generador de Estructura para Reportes de Auditoría; Endpoint de Exportación de Reportes en PDF | T3-09 | API de cumplimiento y reportes | Implementar tablas, solicitud de reporte y generación de PDF; desarrollo en rama `5374cb5`, `7dbdd54` e integración `e882b34`, `5d5acc1`. | Por estimar | Taza Curay, Eduardo Miguel; Guillen Chavez, Eduardo Martín | Completado |
| US42 | Documentación Swagger/OpenAPI de la API | T3-10 | Documentación de la API | Publicar el documento OpenAPI y la referencia interactiva Scalar; commit `e6f4f9b` y captura en 5.2.3.6. | Por estimar | Guillen Chavez, Eduardo Martín | Verificado en UI |
| US01 / US09 / US11 / US16 / US18 / US24 / US30 / US33 | Autenticación de Usuarios; Monitoreo de Mediciones en Tiempo Real; Visualización General de Proyectos; Consulta de Alertas Generadas; Registro de Incidencia Ambiental; Generación de Reporte Ambiental; Creación de Proyecto Vial; Asociación de Sensores IoT a Puntos de Monitoreo | T3-11 | Integración de la aplicación web | Conectar la interfaz a los repositorios HTTP reales de los contextos y comprobar rutas de lectura; commits `c30ae36`, `f212066`, `9880def`, `55d71fa`, `7505f65`, `b009ef4`, `edaf35b`. | Por estimar | Pancorbo Amorós, Italo Raul | Completado |
| US43 | CRUD de Proyectos Viales vía API | T3-12 | Despliegue del backend | Preparar Dockerfile y publicar el servicio ASP.NET Core en Railway; commit `f8518d2` y captura en 5.2.3.7. | Por estimar | Pancorbo Amorós, Italo Raul (Dockerfile); configuración final de Railway por confirmar | Verificado en UI |
| US01 | Autenticación de Usuarios | T3-13 | Enlace de la Landing Page | Dirigir el registro y el inicio de sesión desde la landing hacia el frontend actual; commits `2713388`, `b277b7e`. | Por estimar | Pancorbo Amorós, Italo Raul | Completado |

**Sprint Board de EcoRoad:** [Sprint 3 en Trello](https://trello.com/invite/b/6af96cc3b31b2f3ac6f7858d/ATTI06b3af4493183313e4c1b7fd9cdafe8cD3C2DA79/sprint-3-ecoroad). La distribución de tarjetas se tomó de la captura proporcionada; el detalle interno de cada tarjeta y sus horas no se pudo consultar desde el informe.

La captura del tablero muestra las 13 tarjetas en **Done** y las listas **To do**, **In Process** y **To Review** con cero tarjetas. La columna Done tiene desplazamiento interno, por lo que no se ven los títulos de todas las tarjetas a la vez.

![Sprint 3: tablero de Trello de EcoRoad con 13 tarjetas en Done](/assets/images/chapter5/Sprint3-Trello-Board.png)

#### 5.2.3.4. Development Evidence for Sprint Review
<a id="5-2-3-4-development-evidence-for-sprint-review"></a>

El backend usa ASP.NET Core sobre .NET 10 y Entity Framework Core con MySQL. Sus contextos de identidad, comercial, proyectos, activos, monitoreo, alertas, incidencias y cumplimiento exponen controladores REST. Las migraciones crean las tablas necesarias; `Program.cs` aplica las migraciones pendientes al iniciar. Los datos de ejemplo automáticos se cargan únicamente en el entorno `Development`, por lo que las cuentas y proyectos de producción deben registrarse o migrarse expresamente.

En el frontend, la integración sustituyó el consumo de datos simulados por repositorios HTTP para los mismos contextos. Se corrigieron diferencias de contratos y se añadió `npm run smoke:real` para comprobar rutas de lectura sin escribir datos. La Landing Page ahora dirige el acceso a la aplicación publicada en Railway, incluso durante la prueba local de la landing.

| Repositorio | Commit | Aporte |
|:---|:---|:---|
| Backend | `c0a7e0d`, `2012d74`, `d32e7ff` | Endpoints de incidencias, acciones correctivas y evidencias |
| Backend | `10b2615`, `bf1b706` | Gestión de proyectos y migración de sus tablas |
| Backend, rama de proyectos | `08beacd`, `d56d160` | Implementación inicial del dominio y API de proyectos |
| Backend, rama de comercial | `ead7ae1`, `c561342` | Modelo y API inicial de suscripciones |
| Backend, rama de alertas | `dea462d`, `2d56059`, `786238b` | Agregados y API iniciales de alertas desarrollados en ramas de trabajo |
| Backend | `649bdeb`, `a7c0f42` | Evaluación de alertas y migración |
| Backend, rama de cumplimiento | `5374cb5`, `7dbdd54` | Entidades y API iniciales de reportes |
| Backend | `e882b34`, `5d5acc1` | Reportes ambientales y migración |
| Backend | `e6f4f9b` | Referencia interactiva Scalar |
| Backend | `f8518d2` | Configuración Docker para Railway |
| Frontend | `c30ae36`, `f212066`, `9880def` | Integración de identidad, comercial, proyectos, activos y monitoreo |
| Frontend | `55d71fa`, `7505f65`, `b009ef4` | Integración de alertas, incidencias y reportes |
| Frontend | `28dfb3f`, `edaf35b` | Captura y evaluación de monitoreo; comprobación de API real |
| Landing Page | `2713388`, `b277b7e` | Enlaces de registro y acceso al frontend de Railway |

#### 5.2.3.5. Execution Evidence for Sprint Review
<a id="5-2-3-5-execution-evidence-for-sprint-review"></a>

Se comprobó manualmente el flujo publicado: desde la Landing Page se llega al registro o al inicio de sesión; se creó una cuenta empresarial de demostración con un correo bajo `ecoroad.example`, se inició sesión y se registró el proyecto **Mejoramiento del corredor vial Santa Rosa–Yangas** con tramo y frente de trabajo. En la aplicación se configuraron un perfil de umbral para PM10 y una regla diurna, se registró una lectura de demostración y se recorrieron las vistas de sensores y puntos, alertas, incidencias, colaboradores y reportes. En la vista de reportes se observó una solicitud vinculada al proyecto. Estas comprobaciones reflejan el recorrido observado; no equivalen a una prueba automatizada de extremo a extremo ni acreditan mediciones ambientales reales.

La siguiente captura muestra la vista de proyectos en el frontend publicado, con la sesión de demostración y el proyecto `VIA-SRY-01` recuperado del backend. Constituye evidencia visual de lectura de datos persistidos, aunque por sí sola no demuestra una nueva autenticación ni el resto del flujo.

![Sprint 3: proyecto vial de demostración listado desde el backend en Railway](/assets/images/chapter5/Sprint3-Project-List.png)

En el detalle del mismo proyecto se observan dos tramos activos, sus progresivas PK y las acciones para agregar, editar o eliminar tramos. La segunda captura muestra el formulario de edición abierto para **Santa Rosa–Yangas**, con los campos de nombre, PK inicial y PK final. Esta evidencia confirma que la interfaz permite llegar a la edición; no muestra una modificación guardada.

![Sprint 3: detalle del proyecto VIA-SRY-01 con dos tramos activos](/assets/images/chapter5/Sprint3-Project-Sections.png)

![Sprint 3: formulario de edición del tramo Santa Rosa–Yangas](/assets/images/chapter5/Sprint3-Section-Edit-Form.png)

Para la revisión formal aún se requieren capturas fechadas o video de los demás pasos del flujo, el resultado de la prueba tras cerrar y volver a iniciar sesión y el registro de defectos encontrados. Las contraseñas, tokens y cadenas de conexión deben quedar fuera de las evidencias. El enlace al tablero de Trello ya figura en 5.2.3.3; falta cotejar las estimaciones y los identificadores de sus tarjetas.

#### 5.2.3.6. Services Documentation Evidence for Sprint Review
<a id="5-2-3-6-services-documentation-evidence-for-sprint-review"></a>

El backend publica el documento OpenAPI en `/openapi/v1.json` y la referencia interactiva Scalar en `/scalar`. Los controladores del código constituyen la fuente para comprobar métodos, cuerpos y respuestas de los servicios reales. A diferencia de los contratos provisionales del Sprint 2, las rutas implementadas incluyen `POST /api/company-accounts`, `POST /api/iam/sessions`, `GET/POST /api/projects`, `GET/POST /api/assets/sensors`, `GET/POST /api/monitoring/measurements`, `GET /api/alerts`, `GET/POST /api/incidents` y `POST /api/compliance-reports`. También existen operaciones específicas para tramos, calibración, umbrales, evaluación de alertas, acciones correctivas, evidencias y generación del documento PDF.

La URL pública de consulta es https://ecoroad-back-end-production.up.railway.app/scalar. La página inicial de Scalar identifica la API EcoRoad y permite descargar el documento OpenAPI; la vista de operaciones muestra las rutas de cuentas empresariales y suscripciones con métodos y parámetros. Las capturas evidencian la publicación de la documentación, no la ejecución exitosa de esos endpoints.

![Sprint 3: vista inicial de la documentación EcoRoad API en Scalar](/assets/images/chapter5/Sprint3-Scalar-Overview.png)

![Sprint 3: operaciones de cuentas empresariales documentadas en Scalar](/assets/images/chapter5/Sprint3-Scalar-Endpoints.png)

#### 5.2.3.7. Software Deployment Evidence for Sprint Review
<a id="5-2-3-7-software-deployment-evidence-for-sprint-review"></a>

La versión integrada utiliza tres servicios en Railway: frontend Vue, backend ASP.NET Core y MySQL. El backend se construye con el `Dockerfile` del repositorio y se conecta a la base de datos mediante configuración de entorno. La Landing Page permanece en GitHub Pages y su configuración `assets/app-config.js` apunta al frontend actual. Las direcciones observadas durante la revisión son:

- Landing Page: https://aplicaciones-web-1asi0730-2620-8130.github.io/EcoRoad-LandingPage/
- Web Application: https://ecoroad-frontend-production.up.railway.app/
- API y documentación: https://ecoroad-back-end-production.up.railway.app/scalar

La vista general de Railway muestra los servicios FrontEnd, BackEnd y MySQL en estado *Online*. El detalle del frontend muestra un despliegue activo y exitoso asociado a un commit de GitHub. En el backend se observa la presencia de `ConnectionStrings__DefaultConnection` con su valor oculto; esto acredita la configuración de la variable, sin exponer la cadena ni demostrar por sí solo una consulta a MySQL.

![Sprint 3: servicios frontend, backend y MySQL en línea en Railway](/assets/images/chapter5/Sprint3-Railway-Services.png)

![Sprint 3: despliegue exitoso del frontend en Railway](/assets/images/chapter5/Sprint3-Frontend-Deployment.png)

![Sprint 3: variable de conexión MySQL configurada en el backend, con valor oculto](/assets/images/chapter5/Sprint3-Backend-Database-Variable.png)

El repositorio de la Landing Page registra el nuevo enlace en `2713388` y su corrección para pruebas locales en `b277b7e`. La captura de GitHub Pages muestra el último despliegue de `main` en estado correcto y marcado como activo. Esto confirma la publicación de la landing actualizada; la prueba del flujo de acceso se documenta en 5.2.3.5.

![Sprint 3: despliegue finalizado y activo de la Landing Page en GitHub Pages](/assets/images/chapter5/Sprint3-Landing-Deployment.png)

#### 5.2.3.8. Team Collaboration Insights during Sprint
<a id="5-2-3-8-team-collaboration-insights-during-sprint"></a>

Para el recuento se consultaron las ramas locales y de seguimiento remoto de los cuatro repositorios (`git log --branches --remotes`) y se contaron hashes únicos, sin commits de merge, entre el **13/10/2026 y el 14/11/2026**, inclusive, según la fecha de commit. Se excluyeron referencias de *stash*. Las distintas firmas `italopancor`, `italopan` y `pancorboitalo-design` se agruparon por el mismo correo de autor. Según la captura de perfil facilitada por el equipo, el usuario de GitHub de Andy es `Andy777sdw` (nombre visible `AndyChensi`); la firma `Andy` del backend y del informe se agrupa con Salcedo Muñoz. Los números son actividad de Git en el periodo, no horas trabajadas ni una medida de calidad; el informe incluye también cambios ajenos al capítulo 5.

| Integrante / autoría agrupada | Backend | Frontend | Landing Page | Report | Total |
|:---|---:|---:|---:|---:|---:|
| Roman Lopez, Miguel Angel Junior (`MiguelRomn`) | 177 | 7 | 0 | 0 | 184 |
| Pancorbo Amorós, Italo Raul (`italopancor`, `italopan`, `pancorboitalo-design`) | 28 | 12 | 2 | 9 | 51 |
| Guillen Chavez, Eduardo Martín (`Eduardox30-wq`) | 14 | 0 | 0 | 0 | 14 |
| Salcedo Muñoz, Andy Alfredo Hipolito (`Andy777sdw`; firma `Andy`) | 8 | 0 | 0 | 2 | 10 |
| Taza Curay, Eduardo Miguel (`Edutaza10`) | 6 | 0 | 0 | 0 | 6 |
| **Total de commits únicos sin merges** | **233** | **19** | **2** | **11** | **265** |

El backend concentró la mayor parte de los commits granulares: Miguel creó la base compartida e implementó IAM, activos, monitoreo e incidencias; Italo desarrolló en ramas iniciales proyectos, comercial y parte de alertas; Andy desarrolló la rama de alertas; Taza desarrolló la rama de cumplimiento; Eduardo integró comercial, proyectos, alertas y cumplimiento en la plataforma. En el frontend, Italo realizó las conexiones a la API real y Miguel aportó ajustes de acceso, navegación, pruebas y herramientas de calidad. La Landing Page recibió dos cambios para enlazarla a Railway. En el informe hubo actualizaciones de Italo y Andy. Algunos commits de ramas iniciales representan trabajo que luego fue sustituido o reimplementado durante la integración; el recuento no debe leerse como 265 entregables finales.

La integración reveló diferencias entre identificadores de empresa, representación de tramos, datos disponibles y rutas de operación. Las correcciones quedaron trazadas en `1ea7d7b`, `95d452b` y `4264b4c`. El aprendizaje técnico observable fue que la ejecución local o con Fake API no garantizaba el comportamiento en producción: hubo que verificar persistencia MySQL, contratos HTTP reales y redirecciones entre la Landing Page y la aplicación. Los acuerdos de retrospectiva del equipo permanecen pendientes de su acta.

### 5.2.4. Sprint 4
<a id="5-2-4-sprint-4"></a>

El Sprint 4 se planifica como una iteración de **corrección, seguridad y validación integral** de la versión conectada a ASP.NET Core y MySQL. El Sprint 3 dejó operativos los módulos principales y los despliegues; por ello, el trabajo siguiente se concentra en cerrar brechas comprobables del recorrido y en verificar los escenarios de aceptación de las historias existentes. Esta sección es un plan inicial y no registra tareas futuras como completadas.

#### 5.2.4.1. Sprint Planning 4
<a id="5-2-4-1-sprint-planning-4"></a>

| Campo | Detalle |
|:---|:---|
| Sprint # | Sprint 4 |
| Sprint Planning Background | Autoevaluación del Sprint 3 a partir del código integrado de frontend y backend, los registros de validación de 5.3 y la evaluación heurística preliminar. No se dispone todavía de correcciones del docente. |
| Date / Time / Location | Por acordar con el equipo; registrar fecha, hora y medio cuando se realice la reunión. |
| Prepared By | Pancorbo Amorós, Italo Raul, como propuesta inicial de coordinación; confirmar en el acta. |
| Attendees | Por registrar en el acta. Se propone convocar a los cinco integrantes del Sprint 3. |
| Sprint 3 Review Summary | Se integraron la aplicación web, servicios ASP.NET Core y MySQL; se publicaron frontend y backend en Railway, la landing en GitHub Pages y la referencia OpenAPI/Scalar. El tablero del Sprint 3 muestra 13 tarjetas en Done. Esto no equivale a validar todos los escenarios de aceptación. |
| Sprint 3 Retrospective Summary | **Autoevaluación preliminar, no acta de retrospectiva:** faltan pruebas documentadas de autorización y aislamiento entre empresas, adjuntos de evidencia con el backend real, trazabilidad completa de alertas e incidencias y contenido detallado del PDF. En 5.3 también quedan respuestas de entrevistas y conclusiones por contrastar. |
| Sprint Goal & User Stories | Mejorar el acceso seguro a datos por empresa y permiso, cerrar la trazabilidad alerta–incidencia, completar la evidencia de campo y comprobar que el reporte presenta datos verificables por proyecto y periodo. Historias a mejorar: US16, US17, US18, US21, US22, US24, US25, US26, US30, US36, US41, US43, US45, US53 y US54. |
| Criterio de revisión | Demostrar con una cuenta de prueba el recorrido: acceso → proyecto/tramo → punto y lectura → alerta → incidencia/acción/evidencia → reporte. Repetirlo después de cerrar y abrir sesión; probar también un usuario sin permiso y otra empresa. Registrar resultados y limitaciones. |
| Sprint 4 Velocity / Sum of Story Points | Por estimar en el Planning. No se infiere velocidad a partir de los commits ni se suman de nuevo los puntos de historias parcialmente implementadas. |

**Alcance y prioridades.** La prioridad alta es impedir acceso indebido a datos y acciones de otra empresa: la revisión local del backend identificó controladores operativos que no declaran autorización y una consulta de proyectos sin filtro de empresa. Antes de cambiar contratos se debe verificar el comportamiento de la versión desplegada y coordinar el envío de credenciales desde el frontend. Después se abordarán el vínculo bidireccional entre alertas e incidencias, la ayuda de PK, los archivos de evidencia y la revisión del PDF. Los ajustes locales de navegación alerta–incidencia y ayuda de PK del frontend quedan **por integrar, probar y desplegar**; no se cuentan como entregados en este informe.

**Definición de terminado propuesta.** Cada tarjeta deberá enlazar historia y criterio de aceptación, incluir responsable y revisor, tener cambio integrado en la rama acordada, superar las comprobaciones pertinentes, aportar una captura o resultado reproducible del flujo real y registrar cualquier restricción. La demostración final debe usar datos de prueba y distinguir claramente funciones reales de las que sigan simuladas.

#### 5.2.4.2. Aspect Leaders and Collaborators
<a id="5-2-4-2-aspect-leaders-and-collaborators"></a>

La siguiente distribución **se propone para el Planning** según los contextos trabajados en Sprint 3. No representa una asignación aceptada ni una medición de aportes futuros. Cada responsable deberá acordar un segundo integrante para revisión e integración.

| Integrante | Aspecto principal propuesto | Colaboración necesaria |
|:---|:---|:---|
| Roman Lopez, Miguel Angel Junior | Autenticación, autorización y permisos en la API (US25, US26, US41). | Coordinar con frontend y otros controladores el contrato de identidad y respuestas 401/403. |
| Guillen Chavez, Eduardo Martín | Contratos y persistencia de proyectos e incidencias, con aislamiento por empresa y evidencia de campo (US22, US36, US43). | Revisar las integraciones entre contextos y el esquema de almacenamiento de adjuntos. |
| Salcedo Muñoz, Andy Alfredo Hipolito | Alertas, criterios de riesgo y vínculo con incidencias (US16, US17, US18, US45). | Revisar junto al frontend la selección de la alerta correcta y el significado de los estados. |
| Taza Curay, Eduardo Miguel | Consolidación del reporte y documento PDF (US24, US53, US54). | Contrastar las fuentes de mediciones, alertas, incidencias y evidencias con los equipos de backend. |
| Pancorbo Amorós, Italo Raul | Recorrido y estados de la aplicación web, navegación, ayuda de PK e integración final (US16, US18, US30, US43). | Coordinar las pruebas de extremo a extremo y el despliegue de frontend y landing. |

#### 5.2.4.3. Sprint Backlog 4
<a id="5-2-4-3-sprint-backlog-4"></a>

Las filas T4-01 a T4-06 agrupan las historias por objetivo técnico en este informe. En la captura actualizada del tablero de Trello, las diez tarjetas visibles por el contador están en `Done`, mientras `To do`, `In Process` y `To Review` muestran cero. Ese estado registra el cierre del tablero; no sustituye la verificación de todos los criterios de aceptación. Las horas de las tarjetas que no se leen en la captura y los Story Points no se infieren.

| Story Id | Story Title | Task Id | Task Title | Task Description / acceptance check | Estimation (Hours) | Assigned To (propuesto) | Status |
|:---|:---|:---|:---|:---|:---|:---|:---|
| US25 / US26 / US41 | Colaboradores, permisos y JWT | T4-01 | Proteger operaciones y aislar empresas | Revisar los controladores operativos, exigir identidad y permiso donde corresponda y derivar la empresa de la sesión. Verificar 401 sin sesión, 403 sin permiso y ausencia de datos de otra empresa. | Por estimar | Roman Lopez, Miguel Angel Junior | Tablero: 10 Done; agrupación T4 no individualizada |
| US22 / US36 / US43 | Evidencia de campo, trazabilidad y proyectos vía API | T4-02 | Persistencia y contratos de evidencia y proyectos | Validar el alcance por empresa de proyectos y tramos; definir y completar la recepción o almacenamiento de adjuntos de evidencia en el backend real, con límites de tipo/tamaño y asociación a una incidencia. | Por estimar | Guillen Chavez, Eduardo Martín | Tablero: 10 Done; agrupación T4 no individualizada |
| US16 / US17 / US18 / US45 | Consulta y evaluación de alertas e incidencias | T4-03 | Trazabilidad de alerta a incidencia | Verificar que el valor, umbral, riesgo y hora se interpretan de forma consistente; abrir la incidencia desde la alerta y volver a la alerta específica. Distinguir el estado del expediente del nivel de riesgo. | Por estimar | Salcedo Muñoz, Andy Alfredo Hipolito | Tablero: 10 Done; agrupación T4 no individualizada |
| US24 / US53 / US54 | Reporte ambiental y exportación PDF | T4-04 | Reporte con fuentes rastreables | Contrastar el PDF generado con los datos del periodo; identificar proyecto, tramo, fechas, mediciones, incidencias y evidencias disponibles. Mostrar claramente las fuentes ausentes y mantener la advertencia de que no certifica cumplimiento. | Por estimar | Taza Curay, Eduardo Miguel | Tablero: 10 Done; agrupación T4 no individualizada |
| US16 / US18 / US30 / US43 | Flujo de proyectos, tramos y alertas | T4-05 | Integración y claridad del frontend | Integrar y comprobar el enlace bidireccional alerta–incidencia y la explicación de PK; revisar errores, estados vacíos y navegación del recorrido completo con la API real. | Por estimar | Pancorbo Amorós, Italo Raul | Tablero: 10 Done; agrupación T4 no individualizada |
| US21 / US22 / US24 / US26 | Cierre con evidencia, reportes y permisos | T4-06 | Validación integral y regresión | Ejecutar casos positivos y negativos con dos empresas y dos roles, cerrar y reabrir sesión, comprobar persistencia y registrar resultado, captura y defecto de cada paso. | Por estimar | Equipo completo; revisor por tarjeta | Tablero: 10 Done; agrupación T4 no individualizada |

**Dependencias para ordenar el tablero.** T4-01 y el alcance por empresa de T4-02 preceden a la prueba integral de permisos. El contrato de adjuntos de T4-02 precede a la integración de evidencia en el frontend y a la verificación del PDF de T4-04. T4-03 y T4-05 deben acordar los parámetros de navegación. T4-06 es la revisión conjunta, no un sustituto de las pruebas de cada tarjeta. La captura permite comprobar los contadores de columnas y leer algunas tarjetas, pero no todas las diez ni su correspondencia exacta con cada agrupación T4.

[Tablero de Trello: Sprint 4 - EcoRoad](https://trello.com/invite/b/6b0a24e62cbadef2c6fd5dac/ATTI85db741183cb1d16c9b05b69172642ed39DD4177/sprint-4-ecoroad)

![Sprint 4: tablero de Trello con diez tarjetas en Done](/assets/images/chapter5/Sprint4-Trello-Done.png)

*Figura. Estado del tablero al cierre observado: diez tarjetas en Done y cero en las otras columnas. Fuente: captura del equipo.*

#### 5.2.4.4. Development Evidence for Sprint Review
<a id="5-2-4-4-development-evidence-for-sprint-review"></a>

El 27 y 28/11/2026 se registraron cambios del Sprint 4 en las ramas indicadas, con los IDs y fechas de commit confirmados en los repositorios cuando están disponibles. Las filas marcadas como Pendiente corresponden a cambios aún sin ID confirmado. Esta tabla documenta evidencia de desarrollo; no acredita por sí sola despliegue ni validación integral.

Cada fila de la tabla se vincula con la tarea T4 del backlog que corresponde a la historia indicada en el mensaje del commit. El autor se contrastó con el historial local de Git cuando el ID estaba disponible; la fila sin ID conserva autor por confirmar. La vinculación con T4 organiza la evidencia de desarrollo y no convierte la tarea completa en un único commit.

| Repository | Branch | Commit Id | Task Id | Autor (GitHub) | Commit Message (proposed) | Commit Message Body / Change | Change Date | Committed on (Date) |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| EcoRoad-Back-End | `develop` | `0506563` | T4-01 | `MiguelRomn` | `fix(iam): report expired invitations accurately for US25` | Presenta el estado vencido en el recurso de invitación cuando supera su plazo, sin alterar el registro persistido. Compilación .NET pendiente de ejecutar en este entorno. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `0db43fc` | T4-01 | `MiguelRomn` | `feat(iam): clarify collaborator invitations and roles for US25` | Muestra permisos del rol antes de invitar, mantiene accesible el enlace para compartir y explica las invitaciones vencidas. Lint, 46 pruebas y compilación ejecutados correctamente. | 2026-11-27 | 2026-11-27 |
| EcoRoad-Back-End | `develop` | `094df38` | T4-01 | `MiguelRomn` | `fix(auth): enforce project permissions and company scope for US26` | Exige sesión para proyectos, permiso de consulta o gestión según la operación, limita resultados y tramos a la empresa autenticada y deriva de la sesión la empresa al crear proyectos. Restringe la lectura del directorio IAM al permiso de gestión. Compilación .NET pendiente en este entorno. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | Pendiente | T4-01 | Por confirmar | `fix(auth): send project session and gate project management for US26` | Envía el token Bearer en solicitudes de proyectos, interpreta el nuevo permiso de gestión y restringe el acceso y la navegación hacia la creación de proyectos. Lint, 46 pruebas y compilación ejecutados correctamente. | 2026-11-27 | Pendiente |
| EcoRoad-Back-End | `develop` | `5e81ed5` | T4-01 | `MiguelRomn` | `feat(iam): include permissions and audience in session JWT for US41` | Incluye audiencia y claims de permisos en el JWT firmado; valida firma, emisor, audiencia, vencimiento e identidad de empresa. Los permisos efectivos se siguen consultando en la base de datos para reflejar cambios o revocaciones. Compilación .NET pendiente en este entorno. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `a2fcf63` | T4-01 | `MiguelRomn` | `fix(iam): discard expired session JWT before API requests for US41` | Descarta localmente JWT vencidos o mal formados antes de restaurar la sesión; el servidor conserva la validación de firma y autorización. Lint, 47 pruebas y compilación ejecutados correctamente. | 2026-11-27 | 2026-11-27 |
| EcoRoad-Back-End | `develop` | `7bc3985` | T4-02 | `Eduardox30-wq` | `feat(incidents): persist and secure field evidence attachments for US22` | Guarda PNG, JPEG o PDF de hasta 2 MB junto con la evidencia y su hash SHA-256 en MySQL; restringe la carga, consulta y descarga a usuarios autorizados de la empresa del incidente. Migración preparada; compilación y prueba con MySQL pendientes en este entorno. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `1ed6c43` | T4-02 | `Eduardox30-wq` | `feat(incidents): upload and download field evidence for US22` | Permite adjuntar archivos en el flujo real, recuperarlos con sesión y conserva la URL externa de evidencias anteriores. Prueba del flujo real, lint y compilación ejecutados correctamente. | 2026-11-27 | 2026-11-27 |
| EcoRoad-Back-End | `develop` | `c719455` | T4-02 | `Eduardox30-wq` | `feat(incidents): record incident comments with author and date for US36` | Agrega comentarios a la incidencia abierta, asignada o atendida, con autor de la sesión y fecha UTC; comprueba permiso y empresa antes de guardar. Migración preparada; compilación y prueba con MySQL pendientes. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `a745235` | T4-02 | `Eduardox30-wq` | `feat(incidents): show and add incident comments for US36` | Muestra el historial de comentarios y permite registrar observaciones desde el detalle del incidente en el modo real. Lint, 48 pruebas y compilación ejecutados correctamente. | 2026-11-27 | 2026-11-27 |
| EcoRoad-Back-End | `develop` | `509ede7` | T4-02 | `Eduardox30-wq` | `feat(projects): complete project and work front endpoints for US43` | Completa PUT y DELETE de proyectos y POST, PUT y DELETE de frentes de trabajo. Reutiliza el permiso de gestión y el aislamiento por empresa; impide eliminar proyectos que aún contienen tramos. Compilación .NET y prueba integrada pendientes. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `3b83761` | T4-03 | `Andy777sdw` | `fix(alerts): show work front and sensor provenance gap for US16` | Muestra el frente asociado a la alerta en el detalle y advierte que el sensor no está registrado en la alerta real. La trazabilidad del sensor sigue pendiente en la API; no se atribuye un dispositivo por inferencia. Prueba focalizada y lint correctos. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `13c047f` | T4-03 | `Andy777sdw` | `feat(alerts): notify site directors of active critical alerts for US17` | Muestra al director de obra un aviso interno para una alerta crítica activa de su empresa y enlaza al detalle. Consulta cada 30 segundos mientras la aplicación está abierta; no implementa correo ni notificación fuera de la sesión. Lint, 48 pruebas y compilación correctos. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `734a6d3` | T4-03 | `Andy777sdw` | `fix(incidents): focus linked incident from alert for US18` | Al llegar desde una alerta, selecciona su incidencia aunque la alerta ya no esté activa y limpia los filtros que ocultaban el expediente. Si aún no existe incidencia y la alerta está activa, conserva la apertura manual. La generación automática del escenario original sigue pendiente. Lint, 48 pruebas y compilación correctos. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `4758e34` | T4-03 | `Andy777sdw` | `fix(monitoring): clarify critical alert threshold for US45` | Aclara que el nivel crítico se calcula sumando el límite y el incremento configurado; muestra el valor crítico resultante antes de guardar la regla. La API ya clasifica automáticamente las mediciones al registrarlas; la evaluación de una alerta por frente sigue siendo una acción independiente. Lint, 48 pruebas y compilación correctos. | 2026-11-27 | 2026-11-27 |
| EcoRoad-Back-End | `develop` | `067a1ea` | T4-04 | `Edutaza10` | `fix(reports): list source references in environmental PDF for US24` | El PDF muestra hasta tres IDs por cada tipo de fuente junto con el total y señala cuando hay más referencias almacenadas. Aclara que el periodo y el detalle de cada fuente no se guardan en el reporte y que el documento no certifica cumplimiento. Compilación .NET pendiente en este entorno. | 2026-11-27 | 2026-11-27 |
| EcoRoad-Back-End | `develop` | `cee2dd3` | T4-04 | `Edutaza10` | `feat(reports): structure audit PDF sections for US53` | Organiza el PDF en identificación, inventario de fuentes e integridad/limitaciones; señala fuentes no proporcionadas y aclara que no almacena periodo, detalle ni frentes. No certifica cumplimiento. `git diff --check` correcto; compilación .NET no disponible en este entorno. | 2026-11-27 | 2026-11-27 |
| EcoRoad-Back-End | `develop` | `3860cd8` | T4-04 | `Edutaza10` | `fix(reports): require report permission for PDF export in US54` | Exige sesión válida y permiso `GenerateReports` al descargar el PDF generado; mantiene 404 para ID inexistente y 400 para reporte aún no generado. Compilación .NET no disponible en este entorno. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `c31e9a9` | T4-04 | `Edutaza10` | `fix(reports): send session token for PDF export in US54` | Envía el token Bearer en las solicitudes al backend de reportes, incluida la descarga del PDF. Prueba de autorización de la descarga, 48 pruebas, lint y compilación correctos. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `a0e2fd4` | T4-05 | `pancorboitalo-design` | `fix(alerts): clarify unavailable linked alerts for US16` | En el modo real, distingue una alerta enlazada que no aparece entre las activas y evita presentar un estado vacío cuando falla la consulta. La API sigue sin ofrecer historial de alertas atendidas. Lint, 48 pruebas y compilación correctos. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `860ef85` | T4-05 | `pancorboitalo-design` | `fix(incidents): explain unavailable alert links for US18` | Al navegar desde una alerta, selecciona el expediente existente y sincroniza su responsable; si no existe incidencia ni alerta activa, explica por qué no se puede abrir una nueva. También aclara la falta de permiso para registrar. La creación automática de incidencias sigue pendiente. Lint, 48 pruebas y compilación correctos. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `2af6b32` | T4-05 | `pancorboitalo-design` | `docs(projects): clarify kilometer post entry for US30` | Aclara en alta y edición de tramos que PK es la progresiva desde el inicio del corredor, que 08+500 equivale a 8 km y 500 m y que se escribe sin el prefijo PK. Vincula la ayuda a ambos campos para lectores de pantalla. Lint, 48 pruebas y compilación correctos. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `8eccbb8` | T4-05 | `pancorboitalo-design` | `feat(projects): add work fronts from project detail for US43` | Integra el POST de frentes del backend en el detalle del tramo para usuarios con `manage_projects`; actualiza la lista visible tras registrar el frente. Edición y eliminación de frentes desde la UI siguen pendientes. Lint, 49 pruebas y compilación correctos. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `5b57a2d` | T4-06 | `Andy777sdw` | `fix(incidents): show resolution and closure audit dates for US21` | El expediente real muestra fecha de atención, fecha de cierre formal y autor del cierre devueltos por la API; distingue la apertura de la incidencia de la detección de la alerta. Prueba de contrato con recarga simulada, 49 pruebas, lint y compilación correctos. Falta validación con backend real, MySQL, dos empresas y dos roles. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `d6bb510` | T4-06 | `Andy777sdw` | `fix(incidents): clarify evidence upload and download errors for US22` | Rechaza archivos vacíos antes de subirlos y muestra el mensaje de la API cuando la descarga devuelve 403 o 404. Prueba local con respuestas simuladas; 50 pruebas, lint y compilación correctos. Falta verificar con MySQL, dos empresas, dos roles y reinicio de sesión. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `bdcb5e5` | T4-06 | `Andy777sdw` | `fix(reports): show stored source totals and period gap for US24` | Al reabrir un reporte, muestra ID del proyecto/sujeto y cantidades de referencias almacenadas por tipo; aclara que el periodo, detalle y frentes no se guardan ni permiten acreditar el corte consultado. Lint, 50 pruebas y compilación correctos. Falta contrastar el PDF con datos reales del periodo y dos empresas. El historial de `develop` no registra un commit separado con este mensaje; los cambios de `real-report-workspace.vue` figuran dentro de `bdcb5e5`, cuyo mensaje solo menciona US26. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `bdcb5e5` | T4-06 | `Andy777sdw` | `fix(auth): hide project mutations without management permission for US26` | Oculta alta, edición y eliminación de tramos y alta de frentes en el detalle real cuando falta `manage_projects`; mantiene la consulta. Prueba local del cliente con respuestas simuladas 401, 403 y 404 al cambiar de sesión; 51 pruebas, lint y compilación correctos. Falta prueba integrada con dos empresas, roles y reinicio de sesión. | 2026-11-27 | 2026-11-27 |
| EcoRoad-FrontEnd | `develop` | `c47b4b7` | T4-05 | `pancorboitalo-design` | `fix(frontend): improve links and descriptions` | Ajusta enlaces y descripciones del frontend; se registra como apoyo a la integración y claridad del recorrido, sin atribuirle una US adicional. | 2026-11-27 | 2026-11-27 |
| EcoRoad-Back-End | `main` | `b2f9771` | T4-02 | `Andy777sdw` | `fix(incidents): migrate comments without a TEXT default` | Corrige la migración de comentarios de incidencias para MySQL durante el despliegue. | 2026-11-28 | 2026-11-28 |
| EcoRoad-Back-End | `main` | `cf5ecc5` | T4-06 | `Andy777sdw` | `fix(api): restore OpenAPI generation for evidence upload` | Restaura la generación del documento OpenAPI para la operación de carga de evidencias. | 2026-11-28 | 2026-11-28 |
| EcoRoad-Back-End | `main` | `f0522ac` | T4-06 | `Andy777sdw` | `fix(commercial): seed active subscription for demo users` | Corrige la suscripción activa de las cuentas de demostración durante la puesta en marcha. | 2026-11-28 | 2026-11-28 |
| EcoRoad-Back-End | `main` | `a82e69e` | T4-06 | `Andy777sdw` | `fix(iam): restore project permission for existing demo admin.` | Restablece el permiso de proyectos del administrador de demostración existente. | 2026-11-28 | 2026-11-28 |

Los IDs anteriores se contrastaron con el historial local de Git para el 27 y 28/11/2026; el ajuste de frontend de US24 para T4-06 se localizó dentro del commit `bdcb5e5` de `Andy777sdw`, mientras que el commit inicial de frontend de US26 para T4-01 sigue pendiente de identificar y se completará cuando el equipo lo confirme. El cambio del informe no demuestra por sí mismo que la versión esté desplegada. Al desplegar el cambio de US41, los JWT anteriores sin audiencia dejarán de ser válidos y los usuarios tendrán que iniciar sesión de nuevo. **El cierre de la tarjeta en Trello no acredita toda la regresión de US26 y T4-01**: falta documentar pruebas con dos empresas y roles distintos y revisar la autorización de los demás controladores operativos. Según la regla funcional indicada por el equipo, solo el rol manager crea proyectos; los demás roles pueden consultarlos y aportar información dentro de los permisos concedidos. La captura de acceso restringido documenta la interfaz de denegación, pero no el rol ni la operación que la produjo.

**Evidencia adicional: Landing Page y datos de demostración.** Además de las tareas T4, el 29/11/2026 se integraron cambios transversales para conectar la Landing Page con la aplicación y para poblar la base de datos con proyectos de demostración. No corresponden a una tarea T4 del backlog.

| Repository | Branch | Commit Id | Task Id | Autor (GitHub) | Commit Message | Change | Committed on (Date) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| EcoRoad-LandingPage | `main` | `18a7240` | Transversal | `MiguelRomn` | `fix(landing): build sign-in and register links from the app base URL` | Evita que los enlaces de inicio de sesión y registro dupliquen la ruta `/iam/login` al construirlos desde la URL base de la aplicación. | 2026-11-29 |
| EcoRoad-LandingPage | `main` | `cba7664` | Transversal | `MiguelRomn` | `fix(landing): align product claims with the web application` | Reemplaza cifras y funciones que la aplicación no ofrece por descripciones coherentes con sus módulos. | 2026-11-29 |
| EcoRoad-LandingPage | `main` | `dbca50d` | Transversal | `MiguelRomn` | `feat(landing): route each target segment to the web application` | Agrega botones por segmento que abren el registro con `?segment=`. | 2026-11-29 |
| EcoRoad-LandingPage | `main` | `2cff75c` | Transversal | `MiguelRomn` | `feat(i18n): translate the whole landing page to Spanish` | El selector de idioma traduce todos los textos con un diccionario. | 2026-11-29 |
| EcoRoad-LandingPage | `main` | `96d88e3` | Transversal | `MiguelRomn` | `feat(landing): add page metadata and team member names` | Agrega metadatos de la página y los nombres de los integrantes. | 2026-11-29 |
| EcoRoad-LandingPage | `main` | `f9d42cb` | Transversal | `MiguelRomn` | `feat(landing): preselect the chosen plan in the registration form` | Los botones de plan abren el registro con `?plan=`. | 2026-11-29 |
| EcoRoad-FrontEnd | `develop` | `5eedc2b` | Transversal | `MiguelRomn` | `chore(scripts): add demo data seeding script for the real API` | Agrega `scripts/seed-demo-data.mjs`, que registra proyectos de demostración por la API real. | 2026-11-29 |
| EcoRoad-FrontEnd | `develop` | `6698f0f` | Transversal | `MiguelRomn` | `feat(commercial): prefill company type and plan from landing links` | El formulario de registro lee `segment` y `plan` y preselecciona tipo de empresa y plan. | 2026-11-29 |

Los commits se integraron mediante los Pull Requests #1 de EcoRoad-LandingPage y #18 de EcoRoad-FrontEnd. Los cambios de la Landing Page dependen de que GitHub Pages publique `main`; esta tabla no acredita por sí sola la publicación.

#### 5.2.4.5. Execution Evidence for Sprint Review
<a id="5-2-4-5-execution-evidence-for-sprint-review"></a>

El recorrido de Sprint Review usa datos de demostración en la aplicación pública de Railway. Las capturas siguientes acreditan consulta de proyectos y tramos, visualización del monitoreo y una interfaz de acceso restringido. Siguen pendientes resultados identificados de acceso autorizado y denegado, alta de evidencia desde la interfaz, transición de incidencia y cotejo entre fuentes del periodo y PDF.

**Carga de datos de demostración (29/11/2026).** El script `scripts/seed-demo-data.mjs` se ejecutó con la cuenta de demostración del rol CompanyAdmin de la empresa `demo-company` contra el backend desplegado en Railway. Siguió el orden recomendado del enunciado: proyecto, tramos con PK, puntos de monitoreo, sensores asignados, calibrados y activados, mediciones manuales, alerta, incidencia con responsable, acción correctiva al 60 %, evidencia en PDF verificada por descarga y reporte PDF.

| Código | Proyecto de demostración | Tramos | Mediciones | Alerta | Incidencia | Reporte |
| --- | --- | --- | --- | --- | --- | --- |
| `DEMO-CLN-01` | Carretera Cañete - Lunahuaná | 2 | 8 | Critical, PM10 = 212 µg/m³ | Asignada, acción al 60 %, evidencia descargable, cerrada | 8 mediciones referenciadas |
| `DEMO-CHL-02` | Mantenimiento Evitamiento Chilca | 1 | 4 | Warning, LAeq = 81 dB(A) | Asignada, acción al 60 %, evidencia descargable | 4 mediciones referenciadas |
| `DEMO-MAL-03` | Rehabilitación accesos Puente Mala | 2 | 4 | Critical, pH = 9,3 | Asignada, acción al 60 %, evidencia descargable | 4 mediciones referenciadas |

Los datos son de demostración y se identifican con el prefijo `DEMO`. En la aplicación pública de Railway, la cuenta visible de Ana Torres consulta una lista de seis proyectos que incluye los códigos `DEMO-CLN-01`, `DEMO-CHL-02` y `DEMO-MAL-03`. Esta captura demuestra la consulta de proyectos desde esa cuenta; por sí sola no registra la secuencia de cierre y nuevo inicio de sesión ni demuestra el aislamiento entre empresas.

![Sprint 4: proyectos de demostración visibles para Ana Torres en Railway](/assets/images/chapter5/Sprint4-Projects-Ana-Torres-Railway.png)

*Figura. Lista de proyectos consultada con la cuenta de Ana Torres en el frontend público. Fuente: captura del equipo.*

Con la cuenta visible de Carlos Mendoza se abrió el detalle de `DEMO-CHL-02`, que muestra un tramo activo, su progresiva `PK 00+000 a 09+800` y el frente `DEMO Bacheo y sello asfáltico`. Desde allí se consultó el dashboard ambiental del mismo proyecto: estado crítico, una lectura LAeq de 83 dBA y última lectura fechada el 28/11/2026. Los otros tres indicadores aparecen `Sin datos`; esta captura demuestra la consulta y la clasificación visibles, no el acto de registrar esa medición.

![Sprint 4: detalle del proyecto Chilca y su tramo](/assets/images/chapter5/Sprint4-Project-Chilca-Detail.png)

*Figura. Proyecto y tramo consultados en el frontend público con la cuenta visible de Carlos Mendoza. Fuente: captura del equipo.*

![Sprint 4: dashboard ambiental del proyecto Chilca](/assets/images/chapter5/Sprint4-Project-Chilca-Monitoring.png)

*Figura. Monitoreo del proyecto Chilca: LAeq de 83 dBA clasificado como crítico y demás parámetros sin datos. Fuente: captura del equipo.*

También se observó la pantalla `Acceso restringido` en el frontend público. La captura no identifica la cuenta, el rol ni la ruta de origen que causó la denegación, por lo que se conserva como evidencia de interfaz y no como prueba completa de 403 o de aislamiento entre empresas.

![Sprint 4: pantalla de acceso restringido en Railway](/assets/images/chapter5/Sprint4-Forbidden-Railway.png)

*Figura. Respuesta visual de acceso restringido; faltan el rol, la acción y el resultado HTTP para cerrar el caso negativo. Fuente: captura del equipo.*

Queda pendiente contrastar cada PDF con las fuentes que muestra la aplicación y documentar los casos autorizados y denegados con cuentas y empresas identificadas. El PDF permite revisar referencias y cantidades; no es una certificación de cumplimiento ambiental.

#### 5.2.4.6. Services Documentation Evidence for Sprint Review
<a id="5-2-4-6-services-documentation-evidence-for-sprint-review"></a>

La referencia pública [EcoRoad API en Scalar](https://ecoroad-back-end-production-64e7b87a.up.railway.app/scalar/#description/introduction) muestra el documento OpenAPI 3.0.4 y el catálogo de módulos publicados, entre ellos Projects, FieldEvidences, Incidents y ComplianceReports. La captura acredita la disponibilidad de la referencia en el dominio de Railway; no demuestra por sí sola la ejecución correcta de cada operación.

![Sprint 4: referencia pública de EcoRoad API en Scalar](/assets/images/chapter5/Sprint4-Scalar-Public-Overview.png)

*Figura. Vista general de Scalar con la URL pública del backend y los módulos documentados. Fuente: captura del equipo.*

La operación `POST /api/incidents/{incidentId}/evidence/upload` documenta la carga `multipart/form-data`, con `incidentId`, notas y archivo; la vista de Scalar indica PNG, JPEG o PDF. La operación `GET /api/compliance-reports/{reportId}/document` documenta la ruta de descarga del reporte y el parámetro obligatorio `reportId`.

![Sprint 4: operación de carga de evidencia en Scalar](/assets/images/chapter5/Sprint4-Scalar-Evidence-Upload.png)

*Figura. Contrato publicado para adjuntar evidencia de campo. La vista muestra campos y tipo de solicitud, no una carga ejecutada. Fuente: captura del equipo.*

![Sprint 4: operación de descarga de reporte en Scalar](/assets/images/chapter5/Sprint4-Scalar-Report-Download.png)

*Figura. Contrato publicado para descargar el documento de un reporte. La respuesta 200 visible no acredita una descarga realizada. Fuente: captura del equipo.*

Queda por documentar con pruebas o especificaciones verificadas los contratos 401/403, el filtrado por empresa y los límites de adjuntos. En la captura de descarga, Scalar solo muestra la respuesta 200; no se infieren otros códigos ni un esquema de PDF a partir de ella.

#### 5.2.4.7. Software Deployment Evidence for Sprint Review
<a id="5-2-4-7-software-deployment-evidence-for-sprint-review"></a>

El frontend público está disponible en [EcoRoad Web Application](https://ecoroad-frontend-production-b8da08f5.up.railway.app/iam/login?redirect=/projects) y la documentación del backend en [Scalar](https://ecoroad-back-end-production-64e7b87a.up.railway.app/scalar/#description/introduction). La disponibilidad de estas URL se evidencia con las capturas de despliegue y de Scalar; el recorrido autenticado se documenta en 5.2.4.5.

Las capturas del entorno `production` de Railway muestran los servicios EcoRoad-FrontEnd, EcoRoad-Back-End y MySQL en línea. Las vistas de despliegue de frontend y backend muestran una versión activa y el mensaje `Deployment successful`. La vista de MySQL muestra las tablas de la base de datos importada, incluida `__EFMigrationsHistory`. Estas capturas acreditan el estado observado de los servicios y la presencia del esquema; la validación del recorrido funcional se documentará por separado en 5.2.4.5.

![Sprint 4: servicios frontend, backend y MySQL en línea en Railway](/assets/images/chapter5/Sprint4-Railway-Services.jpg)

*Figura. Servicios de EcoRoad en el entorno production de Railway. Fuente: captura del equipo.*

![Sprint 4: despliegue activo y exitoso del frontend en Railway](/assets/images/chapter5/Sprint4-Frontend-Deployment.jpg)

*Figura. Despliegue del frontend marcado como Active y Deployment successful. Fuente: captura del equipo.*

![Sprint 4: despliegue activo y exitoso del backend en Railway](/assets/images/chapter5/Sprint4-Backend-Deployment.jpg)

*Figura. Despliegue del backend marcado como Active y Deployment successful. Fuente: captura del equipo.*

![Sprint 4: tablas visibles en el servicio MySQL de Railway](/assets/images/chapter5/Sprint4-Railway-MySQL-Tables.png)

*Figura. Tablas visibles en MySQL, entre ellas el historial de migraciones de EF Core. Fuente: captura del equipo.*

La base importada contenía las migraciones en una tabla cuyo nombre estaba en minúsculas. En Railway se copiaron los 11 registros a `__EFMigrationsHistory`, que el backend consulta al iniciar; después de reiniciar el servicio, el despliegue quedó activo. Falta registrar los IDs exactos de los commits desplegados. Las consultas autenticadas de proyectos y monitoreo observadas en la aplicación pública se presentan en 5.2.4.5. No se incluyen valores de conexión ni secretos.

#### 5.2.4.8. Team Collaboration Insights during Sprint
<a id="5-2-4-8-team-collaboration-insights-during-sprint"></a>

Las vistas de GitHub Insights → Contributors de [EcoRoad-Back-End](https://github.com/Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-Back-End/graphs/contributors) y [EcoRoad-FrontEnd](https://github.com/Aplicaciones-Web-1ASI0730-2620-8130/EcoRoad-FrontEnd/graphs/contributors) muestran actividad de cinco cuentas en cada repositorio. En ambas capturas el filtro es `Last month`, con contribuciones por commits en `main` y exclusión de commits de merge; por ello, sus totales no se atribuyen íntegramente al Sprint 4. La evidencia de cambios específicos de esta iteración se detalla por commit en 5.2.4.4.

![Sprint 4: colaboradores visibles en GitHub Insights del backend](/assets/images/chapter5/Sprint4-Backend-Contributors.png)

*Figura. Actividad de colaboradores del backend durante el periodo «Last month» mostrado por GitHub. Fuente: GitHub Insights, captura del equipo.*

![Sprint 4: colaboradores visibles en GitHub Insights del frontend](/assets/images/chapter5/Sprint4-Frontend-Contributors.png)

*Figura. Actividad de colaboradores del frontend durante el periodo «Last month» mostrado por GitHub. Fuente: GitHub Insights, captura del equipo.*

Para la semana **21–28 de noviembre de 2026**, GitHub Pulse muestra **13 commits en `main` de cuatro autores** en el backend y **17 commits en `main` de cinco autores** en el frontend, excluidos los merges. En ambas vistas se observan cero pull requests fusionados durante ese intervalo. Estos datos corresponden al filtro `Period: 1 week`; no sustituyen el cotejo de cada commit con su tarea.

| Repositorio | Autores en Pulse | Commits en `main` (sin merges) | Commits en todas las ramas (sin merges) |
|:---|---:|---:|---:|
| EcoRoad-Back-End | 4 | 13 | 14 |
| EcoRoad-FrontEnd | 5 | 17 | 17 |
| **Total entre repositorios** | **5 cuentas distintas** | **30** | **31** |

El total de autores distintos se obtiene de las cuentas visibles en ambos repositorios, sin sumar dos veces a una misma persona. Los 30 commits en `main` son la suma de los conteos de Pulse para los dos repositorios; no equivalen a 30 historias o tareas terminadas.

![Sprint 4: GitHub Pulse del backend, semana del 21 al 28 de noviembre](/assets/images/chapter5/Sprint4-Backend-Pulse-Week.png)

*Figura. Resumen semanal de actividad del repositorio backend. Fuente: GitHub Pulse, captura del equipo.*

![Sprint 4: GitHub Pulse del frontend, semana del 21 al 28 de noviembre](/assets/images/chapter5/Sprint4-Frontend-Pulse-Week.png)

*Figura. Resumen semanal de actividad del repositorio frontend. Fuente: GitHub Pulse, captura del equipo.*
El tablero actualizado registra diez tarjetas en Done; falta incorporar el acta o registro del Planning y la Review, sus asistentes, las decisiones y los revisores por tarjeta, así como los bloqueos y aprendizajes reales de la retrospectiva. La cantidad de commits no se utiliza como medida de desempeño individual. Los resultados de entrevistas y la reevaluación heurística se actualizarán en 5.3 con respuestas verificadas.

## 5.3. Validation Interviews
<a id="5-3-validation-interviews"></a>

Esta sección documenta el diseño de las entrevistas de validación de la versión integrada de EcoRoad y los registros disponibles. Las preguntas son una guía semiestructurada: el entrevistador puede pedir ejemplos y profundizar en las respuestas. Las respuestas y conclusiones se atribuyen a participantes solo cuando constan en su registro o evidencia.

### 5.3.1. Diseño de Entrevistas
<a id="5-3-1-diseno-de-entrevistas"></a>

**Objetivo:** evaluar si EcoRoad ayuda a registrar proyectos viales, organizar el monitoreo ambiental, interpretar alertas, atender incidencias y preparar evidencia para reportes. También se busca identificar dificultades de uso y funciones faltantes antes de proponer mejoras.

**Segmentos a entrevistar por separado:**

- **Empresas constructoras viales:** responsable de obra, gerente de proyecto, ingeniero o supervisor ambiental involucrado en la ejecución de nuevos frentes.
- **Empresas de mantenimiento vial:** responsable de conservación, supervisor de tramos, gerente de contratos, ingeniero o consultor ambiental que atienda varios puntos o intervenciones recurrentes.

Aplicar las preguntas comunes a ambos segmentos y después únicamente el bloque específico que corresponda. Registrar además el cargo concreto del participante para interpretar sus respuestas; el cargo no sustituye al segmento de su organización.

**Datos por completar antes de entrevistar:** número y criterio de selección de participantes; fechas; modalidad; duración; entrevistador; vínculo del participante con el proceso; método de consentimiento y autorización para grabar o citar. Usar códigos como `E01` en el informe y registrar datos personales solo cuando sea necesario y exista autorización.

#### Protocolo de entrevista

1. Explicar que se evalúa el producto, que no hay respuestas correctas y que la participación es voluntaria. Solicitar consentimiento para tomar notas y, por separado, para grabar.
2. Preguntar por la práctica actual del participante antes de mostrar EcoRoad.
3. Compartir la Landing Page y la aplicación publicada. Usar una cuenta de demostración autorizada y datos ficticios; no pedir al participante que introduzca credenciales personales.
4. Plantear tareas concretas y observar qué pasos intenta realizar, dónde se detiene y qué espera ver. Evitar guiarlo hasta que haya terminado cada tarea.
5. Formular las preguntas de cierre, registrar citas textuales breves con permiso y confirmar que el resumen representa su opinión.

**Tareas comunes sugeridas para la prueba:** llegar desde la Landing Page al registro o inicio de sesión; encontrar un proyecto y su tramo; localizar un punto o sensor; interpretar una lectura PM10 y una alerta; revisar una incidencia y su acción correctiva; encontrar las fuentes de un reporte ambiental. Para constructoras, pedir que identifique un frente de obra y a quién asignaría la atención de una alerta. Para mantenimiento vial, pedir que localice un tramo o intervención de conservación y explique cómo priorizaría varios puntos con problemas simultáneos. Si alguna tarea requiere modificar datos de producción, usar un registro de demostración acordado y anotarlo en el acta.

#### Preguntas comunes para ambos segmentos

**Contexto del participante**

1. ¿Cuál es tu función en un proyecto vial y qué decisiones ambientales tomas o apoyas?
2. ¿Cómo registran hoy proyectos, tramos, puntos de monitoreo, mediciones e incidencias? ¿Qué herramientas utilizan?
3. ¿Qué información necesitas consultar con más frecuencia y cuánto tarda normalmente en estar disponible?

**Durante la prueba de EcoRoad**

4. Al ver la Landing Page, ¿qué entiendes que ofrece EcoRoad y a quién está dirigido? ¿Qué esperarías al pulsar el botón de registro?
5. ¿Te resultó claro cómo encontrar el proyecto, sus tramos y frentes de trabajo? ¿Qué dato te faltó para identificar el lugar correcto?
6. ¿Cómo interpretarías el valor de una medición, los umbrales y el estado de una alerta? ¿Qué harías después de verla?
7. ¿Qué información necesitarías para asignar, documentar y cerrar una incidencia de forma responsable?
8. ¿El reporte mostrado reúne la información que necesitarías para una revisión interna o una auditoría? ¿Qué evidencia o dato falta?
9. ¿En qué momento dudaste, tuviste que retroceder o necesitaste ayuda? Describe qué esperabas que ocurriera.

**Cierre**

10. ¿Qué parte del flujo te ahorraría trabajo en una situación real y cuál no utilizarías todavía? ¿Por qué?
11. ¿Qué riesgo o limitación te impediría usar EcoRoad con datos de un proyecto real?
12. Si pudieras cambiar una sola cosa antes de volver a probarlo, ¿cuál sería?
13. En una escala de 1 a 5, ¿qué tan fácil fue completar las tareas? ¿Qué explica esa calificación?

#### Preguntas específicas: empresas constructoras viales

Aplicar este bloque después de las preguntas comunes a participantes que ejecutan obras nuevas o ampliaciones.

14. Cuando se abren o desplazan frentes de construcción, ¿cómo deciden dónde colocar o reubicar los puntos de monitoreo? Muéstranos cómo lo representarías mediante proyectos, tramos y frentes en EcoRoad.
15. Si una medición supera el umbral mientras se ejecuta movimiento de tierras, ¿quién debe recibir la alerta, quién puede detener o ajustar la actividad y qué información necesita para decidir?
16. ¿Cómo asignan hoy responsables y plazos para acciones correctivas entre contratista, supervisión ambiental y dirección de obra? ¿Qué parte de ese seguimiento podrías hacer en la pantalla de incidencias y qué falta?
17. Para sustentar una inspección durante la construcción, ¿qué fotos, ubicaciones, fechas, mediciones y aprobaciones deben quedar vinculadas al incidente o al frente?
18. Si gestionas varios proyectos o frentes activos a la vez, ¿qué criterio usarías para priorizar cuál revisar primero? ¿La vista actual de EcoRoad te permite hacerlo?
19. ¿Qué dato del reporte ambiental necesitarías presentar a la supervisión o a la entidad contratante que todavía no aparece en el PDF de demostración?

#### Preguntas específicas: empresas de mantenimiento vial

Aplicar este bloque después de las preguntas comunes a participantes que conservan, rehabilitan o intervienen tramos existentes.

20. ¿Cómo organizan las intervenciones recurrentes a lo largo de varios kilómetros o contratos: por carretera, tramo, progresiva, cuadrilla o fecha? ¿Cómo lo representarías en EcoRoad?
21. Cuando surgen alertas en varios puntos alejados entre sí, ¿cómo priorizan la visita de la cuadrilla? ¿Qué datos de ubicación, gravedad y última lectura faltan en la vista actual?
22. Al mover un sensor de un tramo a otro, ¿qué historial de ubicación, calibración y mediciones necesitan conservar para que las lecturas sigan siendo comparables?
23. Si una incidencia reaparece después de una reparación o limpieza, ¿cómo la relacionan con intervenciones anteriores y cómo verificarían que la medida correctiva funcionó?
24. ¿Qué información necesitan consolidar por periodo y por contrato para reportar el mantenimiento ambiental a la entidad responsable? ¿Qué parte pueden obtener hoy del reporte de EcoRoad?
25. En una jornada con tareas planificadas y emergencias, ¿qué aviso o resumen permitiría al supervisor distinguir un problema nuevo de uno ya atendido?

En ambos segmentos se puede profundizar en trazabilidad de mediciones, criterios de umbral y evidencias de campo según el cargo. No sugerir que la aplicación certifica cumplimiento normativo: el PDF actual resume identificadores y cantidades y no incorpora firma criptográfica verificada.

### 5.3.2. Registro de Entrevistas
<a id="5-3-2-registro-de-entrevistas"></a>

Repetir esta ficha por participante, sin sustituir sus respuestas por una interpretación del equipo:

| Campo | Registro |
|:---|:---|
| Código, segmento y perfil | `[E01; constructora o mantenimiento vial; cargo y tipo de organización]` |
| Fecha, duración y modalidad | `[pendiente]` |
| Entrevistador y consentimiento | `[pendiente; indicar si autorizó notas, grabación y cita]` |
| Tareas completadas / con ayuda / no completadas | `[pendiente; anotar el motivo observado]` |
| Necesidades y problemas previos | `[pendiente; preguntas 1–3]` |
| Hallazgos durante el recorrido | `[pendiente; preguntas 4–9, tarea del segmento y observaciones]` |
| Valor percibido y barreras | `[pendiente; preguntas 10–12]` |
| Facilidad de uso y explicación | `[pendiente; respuesta a la pregunta 13]` |
| Necesidades propias del segmento | `[pendiente; preguntas 14–19 para constructoras o 20–25 para mantenimiento vial]` |
| Citas autorizadas | `[pendiente; entrecomillar solo palabras efectivamente pronunciadas]` |
| Evidencia | `[enlace a notas, audio o video autorizado; conservar fuera del repositorio si contiene datos personales]` |

#### Entrevista 1 – Empresas constructoras

![Entrevista 1 – Empresas constructoras](../assets/images/entrevista1-empresasContructoras.jpeg)

*Figura 1. Entrevista virtual realizada para la validación de EcoRoad en el segmento de empresas constructoras. Fuente: elaboración propia (2026).*


| Campo | Registro |
|:---|:---|
| **Código y perfil** | **E01 – Guillermo Guillén.** Participante de la validación de EcoRoad para el segmento de empresas constructoras. Cargo y organización por confirmar. |
| **Fecha, duración y modalidad** | 14/11/2026 (según la grabación). Duración aproximada: 15 minutos y 35 segundos. Modalidad virtual mediante Google Meet. |
| **Entrevistador y consentimiento** | En la grabación aparece Eduardo Tezza Curay; está pendiente confirmar si fue el entrevistador. No se ha verificado la autorización para notas, grabación y citas textuales. |
| **Tareas completadas / con ayuda / no completadas** | Se recorrieron los módulos de proyectos, monitoreo ambiental, historial de indicadores, sensores, alertas, reportes y colaboradores. No se pudo verificar qué tareas completó Guillermo de forma autónoma o con ayuda. |
| **Necesidades y problemas previos** | El guion abordó la priorización de frentes de trabajo, la asignación de acciones correctivas y la supervisión de múltiples proyectos. Las respuestas específicas del participante están pendientes de transcripción. |
| **Hallazgos durante el recorrido** | Se observaron las funcionalidades de monitoreo, sensores, alertas ambientales y reportes. El historial de indicadores no mostró lecturas para los filtros seleccionados y la sección de reportes no presentó informes generados. |
| **Valor percibido y barreras** | El guion evaluó la utilidad de las alertas, los indicadores ambientales y la supervisión de proyectos. La valoración real de Guillermo está pendiente de transcripción. |
| **Facilidad de uso y explicación** | Se presentó la navegación por los módulos principales. La opinión del entrevistado sobre la facilidad de uso requiere confirmación. |
| **Citas autorizadas** | Pendiente de verificar las declaraciones textuales y la autorización para utilizarlas. |
| **Evidencia** | [Ver grabación de la entrevista a Guillermo Guillén](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241d483_upc_edu_pe/IQCqPKYld0igT5AlgPayxBqbAayMrjuZTmtbagiBsJAQD4Y?e=gyO5HQ) |

#### Entrevista 2 – Empresas constructoras

![Entrevista 2 – Empresas constructoras](../assets/images/entrevista2-empresasConstructoras.png)

*Figura 2. Entrevista virtual realizada para la validación de EcoRoad en el segmento de empresas constructoras. Fuente: elaboración propia (2026).*

| Campo | Registro |
|:---|:---|
| **Código y perfil** | **E02 – Viktor Gabriel Herrera.** Ingeniero de campo de una empresa constructora (segmento de empresas constructoras). Apoya a la jefatura de SSOMA en el seguimiento de tramos viales. Código sujeto a confirmación con el equipo. |
| **Nombres, apellidos, edad y distrito** | Viktor Gabriel Herrera. 29 años. Distrito: Chorrillos. |
| **Fecha, duración y modalidad** | 15/11/2026. Duración aproximada: 12 minutos y 24 segundos. La entrevista comienza en el minuto 00:00 del video. Modalidad virtual mediante videollamada. |
| **Entrevistador y consentimiento** | En la grabación aparece Miguel Román López como entrevistador. Consentimiento para notas, grabación y cita textual: Confirmado. |
| **Tareas completadas / con ayuda / no completadas** | Según sus respuestas, ubicó el proyecto `VIA-SRY-01` y sus tramos directamente. Interpretó las mediciones PM10 y el estado de la alerta. Dudó al pasar de la alerta al incidente generado y tuvo que usar el menú lateral para llegar a la sección de incidencias. Revisó el reporte en PDF. Lo anterior es lo declarado por el entrevistado; está pendiente verificarlo contra el video. |
| **Necesidades y problemas previos** | Registra mediciones e incidencias en hojas de Excel compartidas en Drive y grupos de WhatsApp. Cruzar las fotos con la tabla de mediciones es lo más tedioso y a veces se pierden mensajes o se pisan versiones. Obtener el consolidado diario tarda entre 4 horas y un día. |
| **Hallazgos durante el recorrido** | Entendió con rapidez la propuesta de la Landing Page. Echó en falta un filtro por progresivas. Esperaba que el código de la alerta llevara directo al incidente. Necesitaría ver si una medición viene de un equipo portátil o de una estación fija, y el código de calibración. |
| **Valor percibido y barreras** | Ahorraría tiempo con la centralización de mediciones por tramo y el resumen en PDF con un clic. No usaría todavía el cierre de incidentes si no permite adjuntar varias fotos o actas firmadas. Menciona como limitaciones la conectividad en tramos sin señal y quién puede editar o borrar una medición ya subida. |
| **Facilidad de uso y explicación** | 4 de 5. Valora la interfaz limpia y los términos propios de proyectos viales. No da 5 por el salto entre el módulo de alertas y el de incidentes. |
| **Evidencia** | [Ver grabación de la entrevista a Viktor Gabriel Herrera](https://1drv.ms/v/c/6a55f7e464b104a9/IQCT08RctrLwT70FONFq_iwdAVCdN1m54ZUK0qMihwGpTIE?e=N2cq6Q). Inicio en 00:00 y duración de 12:24. |

**Perfil objetivo y subjetivo.** Es ingeniero de campo, coordina a unos 12 operarios y 3 capataces de frente, y sus decisiones ambientales incluyen programar el riego de vías con cisternas, reubicar acopios de material excedente y responder a las no conformidades ambientales de la supervisora. Trabaja con Excel, Drive y WhatsApp, y usa progresivas o kilómetros y coordenadas UTM como referencia. Dispositivos, navegador, marcas, influencias y rasgos de personalidad: Android y Windows. Una persona tranquila y responsable.

**Resumen de la entrevista.** Viktor Gabriel Herrera trabaja en una empresa constructora y hoy gestiona la información ambiental de los tramos con hojas de Excel y mensajes de WhatsApp. Describe que los técnicos envían fotos con coordenadas, que un asistente las consolida por la noche y que armar el consolidado del día puede tardar entre 4 horas y un día. Para sus decisiones necesita saber qué puntos de polvo (PM10) o ruido están cerca del límite en los frentes activos y qué incidentes siguen abiertos.

Al ver la Landing Page entendió que EcoRoad es una plataforma web para controlar el impacto ambiental y los frentes de obras viales, dirigida a ingenieros residentes, especialistas SSOMA y supervisores, y esperaba que el registro le permitiera crear una cuenta con su correo de empresa y elegir su rol o asociarse a un consorcio. Encontró el proyecto `VIA-SRY-01` del corredor Santa Rosa-Yangas sin dificultad y comprendió la división por tramos y frentes, aunque buscó un filtro por progresivas.

Sobre el monitoreo, considera que el indicador PM10 y los colores de estado permiten ver qué se disparó sin revisar fila por fila, y entiende el valor medido y el umbral superado. Para confiar plenamente en el dato pediría una etiqueta que indique si proviene de un equipo manual o de una estación fija y el código de calibración. Ante una alerta en rojo, su primera acción sería llamar al capataz del frente para enviar el camión cisterna.

En incidentes, vio el estado y la acción correctiva asociada. Para asignar y cerrar una incidencia en la práctica pediría el nombre y cargo del responsable, una fecha límite y un campo obligatorio para subir la foto del "después" con fecha y hora antes de marcarla como resuelta. Respecto al reporte, lo considera ordenado para reuniones de avance con gerencia o el cliente, y antes de descargarlo revisaría las fechas del corte y las coordenadas UTM. Indica que para una auditoría formal ante OEFA o MTC no bastaría por sí solo, porque allí se exigen certificados de laboratorio y cadenas de custodia firmadas.

Dudó al pasar de la alerta al incidente: esperaba que el código de la alerta abriera el detalle del incidente y tuvo que ir al menú lateral. Por eso su única mejora sería un enlace directo desde cada alerta hacia su incidente y su frente en el mapa o croquis. Calcula que el resumen en PDF con un clic le ahorraría al menos un par de horas cada viernes. Como barreras señala la falta de conectividad en tramos de sierra o quebradas, que exigiría guardar datos sin conexión, y la necesidad de controlar quién edita o borra mediciones. Calificó la facilidad de uso con 4 de 5.

En las repreguntas del segmento indicó que ver las alertas agrupadas por tramo le permite decidir a qué frente enviar primero la cuadrilla de mitigación. Para asignar una acción correctiva necesita responsable, plazo máximo, recursos requeridos y nivel de criticidad. Si gestionara varios proyectos, le sería indispensable un tablero tipo semáforo que compare cuántas alertas críticas o incidentes vencidos tiene cada consorcio.

| N.º | Respuesta registrada (resumen) |
|:---|:---|
| P1 | Ingeniero de campo; apoya a SSOMA; coordina 12 operarios y 3 capataces; programa riego con cisternas, reubica acopios y atiende no conformidades. |
| P2 | Excel en Drive, WhatsApp, fotos con coordenadas; pasan a una matriz por progresiva. Tedioso: cruzar fotos con mediciones y versiones pisadas. |
| P3 | Puntos de PM10 o ruido cercanos al límite e incidentes abiertos; el consolidado tarda de 4 horas a un día. |
| P4 | Plataforma web para controlar impacto ambiental y frentes; espera crear cuenta con correo de empresa y elegir rol o consorcio. |
| P5 | Ubicó `VIA-SRY-01` sin dificultad; echó en falta un filtro por progresivas. |
| P6 | Los colores y PM10 ayudan; pediría etiqueta manual o estación fija y código de calibración; ante alerta roja llamaría al capataz. |
| P7 | Pediría responsable con cargo, fecha límite y foto del "después" con fecha y hora obligatoria. |
| P8 | Sirve para reuniones internas y cliente; para auditoría OEFA o MTC faltan certificados de laboratorio y cadenas de custodia. |
| P9 | Dudó al pasar de la alerta al incidente; esperaba un enlace directo. |
| P10 | Ahorraría un par de horas cada viernes; no usaría aún el cierre sin adjuntar varias fotos o actas. |
| P11 | Conectividad en sierra y quebradas; permisos para editar o borrar mediciones. |
| P12 | Enlace directo de cada alerta a su incidente y a su frente en el mapa o croquis. |
| P13 | 4 de 5; no 5 por el salto entre alertas e incidentes. |
| Repreguntas | Agrupar alertas por tramo decide el frente prioritario; acción correctiva requiere responsable, plazo, recursos y criticidad; tablero tipo semáforo para varios proyectos. |


#### Entrevista 3 – Empresas de mantenimiento vial (segmento 2)

![Captura de la entrevista 3 del segmento de mantenimiento vial](../assets/images/entrevista3-mantenimiento-vial.png)

*Figura 3. Captura de la videollamada de validación con Keler Panduro mientras se presenta la landing de EcoRoad. Fuente: grabación proporcionada por el equipo (2026).*

| Campo | Registro |
|:---|:---|
| **Código y perfil** | **E03 – Keler Panduro.** Participante del segmento de empresas de mantenimiento vial. Cargo y organización por confirmar. |
| **Fecha, duración y modalidad** | Fecha de realización por confirmar. El archivo dura **4 min 03 s** (242,83 s). Entrevista virtual por Google Meet, con pantalla compartida. |
| **Entrevistador y consentimiento** | La ventana de Meet identifica a **Italo Pancorbo** como presentador. El guion incluye una solicitud de autorización para notas y grabación, pero la respuesta escrita está marcada como «ejemplo»; falta confirmar en el audio el consentimiento y quién formuló todas las preguntas. |
| **Recorrido observado** | La grabación muestra la landing y la aplicación: detalle del proyecto Santa Rosa–Yangas con dos tramos, incidencias y reportes. Esto acredita la presentación de las pantallas, no la realización autónoma de tareas por Keler. |
| **Datos visibles durante la demostración** | Proyecto `VIA-SRY-01`; tramos Chorrillos–Surco y Santa Rosa–Yangas; una incidencia PM10 en progreso; reporte para el rango visible con dos mediciones, una alerta activa, un incidente y cero evidencias de campo. Son datos de la interfaz, no respuestas del entrevistado. |
| **Necesidades, valor percibido y facilidad de uso** | El guion propone indagar estos aspectos, pero sus respuestas modelo no se atribuyen a Keler hasta contrastarlas con el audio. La calificación de **3/5** del ejemplo no se registra como resultado de la entrevista. |
| **Citas autorizadas** | Pendientes de transcripción literal y confirmación de autorización. |
| **Evidencia** | [Grabación de la entrevista del segmento 2](https://1drv.ms/v/c/113B281D1AF386CE/IQB7xEz59ZSRS5gaw-FaNzh6AQLRUD_P2HKfBxUgr-4m6p8?e=7bTvMu). Captura incluida en la Figura 3. |


#### Entrevista 4 – Empresas de mantenimiento vial (segmento 2)

![Entrevista 4 – Empresas de mantenimiento vial](../assets/images/entrevista4-mantenimiento-vial.png)

*Figura 4. Entrevista virtual realizada para la validación de EcoRoad en el segmento de empresas de mantenimiento vial. Fuente: elaboración propia (2026).*

| Campo | Registro |
|:---|:---|
| **Código y perfil** | **E04 – Diego Davalos.** Supervisor Ambiental / Jefe de Frente (Segmento de Mantenimiento y Rehabilitación Vial). |
| **Nombres, apellidos, edad y distrito** | Diego Davalos. 26 años. Distrito: Surco. |
| **Fecha, duración y modalidad** | 15/11/2026. Duración exacta: 7 minutos. Modalidad virtual mediante videollamada. |
| **Entrevistador y consentimiento** | Entrevistador: Eduardo Martin Guillen Chavez. Consentimiento para notas, grabación y cita textual: Confirmado. |
| **Tareas completadas / con ayuda / no completadas** | Logró ubicar el proyecto de Rehabilitación y el tramo correspondiente de forma directa. Interpretó correctamente la medición en rojo (PM10 elevado) como una alerta que requiere acción inmediata (regar la vía). En la sección de incidencias, localizó el caso y evaluó la acción correctiva, notando la ausencia de evidencia fotográfica. Dudó brevemente al buscar la opción para generar el reporte ambiental mensual antes de encontrar el botón de exportar/reportes. (Todo completado de forma independiente). |
| **Necesidades y problemas previos** | Actualmente registra las incidencias y alertas casi exclusivamente por grupos de WhatsApp ("el supervisor toma una foto, la manda al grupo y de ahí alguien en oficina lo pasa a un Excel"). El principal problema reportado ("lo que más tiempo quita") es consolidar la información a fin de mes, cruzando el historial de mensajes de WhatsApp con las fotos y el Excel para armar los reportes. |
| **Hallazgos durante el recorrido** | Comprendió perfectamente la visualización de sensores por tramo y el significado de los umbrales superados. La navegación general le pareció intuitiva. Señaló una carencia crítica en el módulo de incidencias: no se pueden visualizar ni subir fotos ("el antes y el después") directamente desde el celular al reporte del incidente. |
| **Valor percibido y barreras** | Ahorro de tiempo: Destaca como muy valioso el monitoreo de sensores en tiempo real (no tener que esperar al reporte del prevencionista al final del día). No usaría todavía: El cierre de incidencias, ya que sin la capacidad de adjuntar fotos de respaldo, de todos modos tendría que seguir usando WhatsApp. Barreras: La necesidad de subir evidencias fotográficas desde el móvil es indispensable para reemplazar sus herramientas actuales. |
| **Facilidad de uso y explicación** | 4 de 5. Calificación justificada por la claridad de los menús y la interfaz intuitiva. El punto descontado se debe a la breve duda al buscar la sección de reportes. |
| **Evidencia** | [Ver grabación de la entrevista a Diego Davalos](https://www.youtube.com/watch?v=zJD4fD1AMGo). Duración de 7 minutos. |

**Temas del guion facilitado por el equipo.** Se pregunta por la función y las necesidades de información ambiental del participante; la identificación de intervenciones mediante tramos y progresivas; la interpretación de una medición PM10 y su alerta; la ubicación, última lectura y estado de atención de un punto; la trazabilidad del traslado y calibración del sensor; la relación entre alerta, incidencia, acciones correctivas y reincidencias; el detalle requerido en el reporte por fecha, tramo y progresiva; las dudas durante el recorrido, la función más útil, una barrera para usar datos reales y una calificación de facilidad de uso. El cierre pide confirmar si el resumen del entrevistador refleja la opinión del participante.

**Respuestas modelo del guion, pendientes de contraste con la grabación.** El texto recibido sugiere como posibles necesidades mostrar contrato y fecha de intervención; ubicación, hora de lectura y atención del punto; fechas de traslado y calibración; vínculo de la incidencia con la alerta e intervenciones anteriores; evidencia de eficacia de la acción; y reportes con mediciones y evidencias por periodo y progresiva. También propone revisar la relación entre alertas e incidencias. Estas formulaciones sirven como pauta de análisis, pero **no constituyen hallazgos atribuidos a Keler Panduro**.

**Pendiente para cerrar el registro:** transcribir las respuestas efectivas, confirmar fecha, cargo, organización, consentimiento, tareas realizadas sin ayuda y calificación real. El archivo incluye audio, pero no subtítulos ni transcripción adjunta. La fecha de modificación del archivo no se usa como fecha de entrevista.

#### Síntesis y decisiones de producto

Después de realizar las entrevistas, resumir los hallazgos por tema y perfil. Indicar cuántos participantes mencionaron cada punto y distinguir lo observado durante una tarea de lo declarado en una respuesta. Evitar porcentajes con muestras pequeñas o no representativas.

| Hallazgo | Evidencia y participantes | Impacto en el flujo | Cambio propuesto | Prioridad / estado |
|:---|:---|:---|:---|:---|
| `[pendiente]` | `[códigos E01…, cita u observación]` | `[pendiente]` | `[pendiente]` | `[pendiente]` |

**Conclusión de validación:** `[pendiente de entrevistas y análisis; describir qué hipótesis se apoyan, cuáles no y qué se probará después]`.

### 5.3.3. Evaluaciones según heurísticas
<a id="5-3-3-evaluaciones-segun-heuristicas"></a>

**Método y alcance.** Evaluación heurística preliminar de escritorio realizada el 15/11/2026 sobre las capturas del Sprint 3 y la grabación de la entrevista E03. Se examinaron la landing, el detalle de proyecto y tramos, la vista de incidencias y la solicitud de reportes. Se aplican las heurísticas de Nielsen pertinentes a lo que muestran esas evidencias; no se presenta como una prueba de usuario ni como una revisión exhaustiva de las diez heurísticas. Las respuestas modelo del guion de E03 no se usan como hallazgos. Escala de gravedad: 0 = sin problema observado; 1 = cosmético; 2 = dificultad menor; 3 = dificultad importante; 4 = impide una tarea crítica. La gravedad es provisional hasta reproducir cada flujo en la aplicación.

| ID | Pantalla y tarea | Heurística | Hallazgo y evidencia | Gravedad | Mejora propuesta | Estado |
|:---|:---|:---|:---|:---:|:---|:---|
| H01 | Landing: comprender la propuesta y entrar a EcoRoad | Consistencia y estándares | En la [captura de E03](../assets/images/entrevista3-mantenimiento-vial.png) la propuesta y los botones principales aparecen en inglés mientras la interfaz muestra la opción `ES`. Puede dificultar la comprensión inicial de usuarios hispanohablantes. La captura no demuestra qué ocurre al cambiar el idioma. | 2 | Verificar el selector y ofrecer el contenido principal de la landing en español cuando se elija `ES`. | Mejora propuesta; probar cambio de idioma. |
| H02 | Detalle del proyecto: identificar un tramo por progresiva | Correspondencia entre el sistema y el mundo real | El [detalle de tramos](/assets/images/chapter5/Sprint3-Project-Sections.png) utiliza `PK 00+000`, `PK 08+500`, etc., sin explicación visible de la sigla ni del formato. El dato es propio del dominio vial, pero puede ser ambiguo para colaboradores nuevos. | 2 | Añadir una ayuda breve: «PK = punto kilométrico; 08+500 equivale al kilómetro 8,5», junto al campo y en el detalle. | Mejora propuesta; probar comprensión con usuarios. |
| H03 | Incidencias: distinguir el estado del expediente y de su atención | Visibilidad del estado del sistema | En la grabación de E03, la incidencia aparece en la columna «En progreso» y su tarjeta muestra además «En observación». Son dos etiquetas de estado visibles para el mismo caso, sin una relación explicada en la vista capturada. | 2 | Etiquetar por separado el estado del expediente y el estado de la alerta o evaluación, con una leyenda breve. | Mejora propuesta; comprobar significado exacto de ambos estados en la aplicación. |
| H04 | Reportes: decidir si el resultado sirve para una entrega formal | Ayuda para reconocer límites del sistema | La [vista de reportes de E03](https://1drv.ms/v/c/113B281D1AF386CE/IQB7xEz59ZSRS5gaw-FaNzh6AQLRUD_P2HKfBxUgr-4m6p8?e=7bTvMu) muestra conteos por proyecto y periodo, incluidos **cero** registros de evidencias de campo. La interfaz sí avisa que el PDF no certifica cumplimiento normativo; falta comprobar si el documento exportado permite rastrear mediciones y evidencias por tramo y progresiva. | 2 | Mostrar un desglose previo por tramo y fecha y advertir cuando el periodo no tiene evidencias; validar el contenido del PDF exportado. | Alcance confirmado en la vista; contenido del PDF pendiente de revisión. |

**Aspectos favorables observados.** El detalle de proyecto agrupa los tramos y muestra sus progresivas y estado en una sola vista. El [formulario de edición](/assets/images/chapter5/Sprint3-Section-Edit-Form.png) presenta «Cancelar» y «Guardar tramo», lo que hace visible la salida sin guardar. La vista de reportes delimita el periodo consultado y advierte explícitamente que el PDF no equivale a una certificación normativa.

**Verificación posterior.** Reproducir H01–H04 en la versión desplegada, comprobar el enlace entre alerta e incidencia, validar las ayudas de los formularios, revisar el PDF exportado y repetir la evaluación tras las correcciones. Las opiniones de E02 y las respuestas reales pendientes de E03 pueden orientar prioridades, pero deben distinguirse de los problemas observados en esta revisión.

## 5.4. Video About-the-Product
<a id="5-4-video-about-the-product"></a>

El video de presentación de EcoRoad está disponible en el siguiente enlace. La captura proporcionada muestra el inicio de la grabación con la Landing Page desplegada en GitHub Pages. Para describir el resto del recorrido funcional en el informe se debe contrastar el contenido completo del video; esta imagen por sí sola no demuestra las pantallas posteriores.

**Video About-the-Product:** [Ver grabación de EcoRoad en OneDrive](https://1drv.ms/u/c/113B281D1AF386CE/IQDXJvOAgkOKTq1vVjRrzu_YAdsxD2o1nmj0KN3a8zEGrZE?e=CgGgNs)

![Inicio del video About-the-Product de EcoRoad: Landing Page y presentador](/assets/images/chapter5/EcoRoad-About-the-Product-Video.png)
