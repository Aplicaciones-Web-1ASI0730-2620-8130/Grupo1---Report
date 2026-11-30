<div align="center">

<img src="assets/UPC_logo_transparente.png" alt="Logo-UPC" width="150">


**Universidad Peruana de Ciencias Aplicadas**<br>
**Carrera de Ingeniería de Software**

**1ASI0730**<br>
**Aplicaciones Web**<br>
NRC<br>
**8130**<br>
**Informe del Trabajo Final**<br>
Docente<br>
**Villafuerte Bazan, Oscar Ivan**<br>
<br>
    <strong>Nombre del Startup:</strong> Caiman
    <br><br>
    <strong>Nombre del Producto:</strong> EcoRoad
    <br><br>

<br>**Integrantes**
| Código      | Apellidos y Nombres                  |
|-------------|--------------------------------------|
| U202418029  | Pancorbo Amorós , Italo Raul         |
| U202421413  | Guillen Chavez , Eduardo Martín      |
| U20241E417  | Salcedo Muñoz , Andy Alfredo Hipolito|
| U20241D483  | Taza Curay , Eduardo Miguel          | 
| U202212897  | Roman Lopez , Miguel Angel Junior    |

**Período 202620**

**Noviembre 2026**

</div>

---

<div style="page-break-after: always;"></div>

## Registro de Versiones del Informe

| Versión | Fecha | Autores | Descripción de modificación |
| :--- | :--- | :--- | :--- |
| **AV1** | 20/9 | Pancorbo Amorós , Italo Raul <br> Guillen Chavez , Eduardo Martín <br> Salcedo Muñoz , Andy Alfredo Hipolito <br> Taza Curay , Eduardo Miguel <br> Roman Lopez , Miguel Angel Junior | Para la entrega AV1 se consolidó la estructura del informe técnico, incluyendo carátula, registro de versiones, tabla de contenidos y la definición de Student Outcomes. <br><br>Capítulo I — Introducción: Se redactó el Startup Profile y el Solution Profile (EcoRoad), detallando la propuesta de valor para la gestión y construcción de proyectos viales. <br><br>Capítulo II — Requirements Elicitation & Analysis: Se realizó el análisis de competidores y el registro de entrevistas a profundidad. Se desarrolló el Needfinding (User Personas, Task Matrix, Journey Mapping), así como el Big Picture EventStorming para identificar los eventos clave del dominio y el Ubiquitous Language basado en los Bounded Contexts definidos.<br><br>Capítulo III — Requirements Specification: Se elaboró el Product Backlog priorizando las User Stories críticas. Se aplicó la metodología de Impact Mapping para alinear las funcionalidades con los objetivos estratégicos del negocio.<br><br>Capítulo IV — Product Design: Se definieron los lineamientos de estilo general y web, junto con la arquitectura de la información del sistema. Se documentó el diseño de las interfaces de usuario a través de wireframes y mock-ups para la Landing Page y la Web Application, abarcando tanto las vistas de escritorio como las adaptaciones móviles. Además, se estableció la arquitectura de software basada en Domain-Driven Design mediante los diagramas del modelo C4 (Contexto, Contenedor y Componentes), y se detalló el diseño técnico incorporando los diagramas de clases y de base de datos para los ocho Bounded Contexts del proyecto. <br><br> Capítulo V — Product Implementation: Se documentó la gestión de configuración de software, estándares de versionamiento (GitFlow) y convenciones de código. Se incluyó la evidencia del Sprint 1, detallando el Sprint Planning, Sprint Backlog (enfocado en US001, US002, US003 y US004), líderes de aspecto, métricas de colaboración y las evidencias del despliegue inicial de la Landing Page en GitHub Pages. |
| **TB1** | 9/10 | Pancorbo Amorós , Italo Raul <br> Guillen Chavez , Eduardo Martín <br> Salcedo Muñoz , Andy Alfredo Hipolito <br> Taza Curay , Eduardo Miguel <br> Roman Lopez , Miguel Angel Junior | Para la entrega del Trabajo Parcial (TB1) se incorporaron y actualizaron los siguientes apartados clave del proyecto EcoRoad:<br><br>Capítulo IV — Product Design: Se perfeccionaron y consolidaron los diagramas de diseño orientado a objetos (clases) y de bases de datos relacionales correspondientes a cada uno de los Bounded Contexts del sistema (Project Management, Identity & Access, Device & Asset Mgmt, Environmental Monitoring, Incident & Mitigation, Document & Evidence, Reports & Compliance y Subscriptions & Payment), alineándolos al enfoque de Monolito Modular.<br><br>Capítulo V — Product Implementation, Validation & Deployment: Se documentó el desarrollo correspondiente al Sprint 2, detallando la asignación de responsabilidades mediante la distribución de Bounded Contexts a cada integrante del equipo (evidenciado en el reporte de participación). Asimismo, se realizaron las correcciones y el levantamiento de observaciones generales del informe técnico estructurado en el avance anterior, asegurando la trazabilidad y calidad de la documentación del sistema. |
| **AV2** | 15/11/2026 | Pancorbo Amorós, Italo Raul <br> Guillen Chavez, Eduardo Martín <br> Salcedo Muñoz, Andy Alfredo Hipolito <br> Taza Curay, Eduardo Miguel <br> Roman Lopez, Miguel Angel Junior | Capítulo V — Se documentó el Sprint 3: planificación, responsables por aspecto, backlog de 13 tareas, integración del frontend con servicios ASP.NET Core y MySQL, documentación OpenAPI/Scalar y despliegues en Railway y GitHub Pages. Se incorporaron el tablero de Trello, las evidencias disponibles, el diseño de entrevistas de validación por segmento y el video About-the-Product. En este README se añadieron las secciones AV2 al índice y el resumen del Student Outcome 5. Las estimaciones, la retrospectiva y las validaciones aún no documentadas conservan su estado pendiente. |
| **TB2** | 29/11/2026 | Pancorbo Amorós, Italo Raul <br> Guillen Chavez, Eduardo Martín <br> Salcedo Muñoz, Andy Alfredo Hipolito <br> Taza Curay, Eduardo Miguel <br> Roman Lopez, Miguel Angel Junior | Se documentó el Sprint 4 en el Capítulo V: backlog y distribución de tareas, evidencias de desarrollo, despliegue de frontend, backend y MySQL en Railway, referencia pública de la API en Scalar, datos de demostración y actividad de colaboración en GitHub. Se actualizaron los anexos y el Student Outcome 5 con las responsabilidades registradas en el informe de participación TB2. El tablero de Trello muestra diez tarjetas en Done; las pruebas integrales que aún no constan se señalan como pendientes. |

<div style="page-break-after: always;"></div>

# Project Report Collaboration Insights

**AV2 — Sprint 3.** El 13/10/2026, los cinco integrantes participaron en la planificación por Discord, organizada por Italo Pancorbo. El equipo distribuyó el trabajo del backend por contextos e integró la aplicación web con los servicios y la base de datos. El [tablero Sprint 3 de EcoRoad](https://trello.com/invite/b/6af96cc3b31b2f3ac6f7858d/ATTI06b3af4493183313e4c1b7fd9cdafe8cD3C2DA79/sprint-3-ecoroad) muestra 13 tarjetas en Done. El detalle de aportes por integrante y la metodología del recuento de commits se documentan en el Capítulo V; el número de commits no equivale a horas ni a calidad del trabajo.

# Tabla de Contenidos

## [Capítulo I: Introducción](#introduccion)

- [1.1. Startup Profile](#1-1-startup-profile)
  - [1.1.1. Descripción de la Startup](#1-1-1-descripcion-de-la-startup)
  - [1.1.2. Perfiles de integrantes del equipo](#1-1-2-perfiles-de-los-miembros-del-equipo)
- [1.2. Solution Profile](#1-2-solution-profile)
  - [1.2.1. Antecedentes y problemática](#1-2-1-antecedentes-y-problematica)
  - [1.2.2. Lean UX Process](#1-2-2-lean-ux-process)
    - [1.2.2.1. Lean UX Problem Statements](#1-2-2-1-lean-ux-problem-statements)
    - [1.2.2.2. Lean UX Assumptions](#1-2-2-2-lean-ux-assumptions)
    - [1.2.2.3. Lean UX Hypothesis Statements](#1-2-2-3-lean-ux-hypothesis-statements)
    - [1.2.2.4. Lean UX Canvas](#1-2-2-4-lean-ux-canvas)
- [1.3. Segmentos objetivo](#1-3-segmentos-objetivos)

---

## [Capítulo II: Requirements Elicitation & Analysis](#2-requirements-elicitation-analysis)

- [2.1. Competidores](#2-1-competidores)
  - [2.1.1. Análisis competitivo](#2-1-1-analisis-competitivo)
  - [2.1.2. Estrategias y tácticas frente a competidores](#2-1-2-estrategias-y-tacticas-frente-a-competidores)
- [2.2. Entrevistas](#2-2-entrevistas)
  - [2.2.1. Diseño de entrevistas](#2-2-1-diseno-de-entrevistas)
  - [2.2.2. Registro de entrevistas](#2-2-2-registro-de-entrevistas)
  - [2.2.3. Análisis de entrevistas](#2-2-3-analisis-de-entrevistas)
- [2.3. Needfinding](#2-3-needfinding)
  - [2.3.1. User Personas](#2-3-1-user-personas)
  - [2.3.2. User Task Matrix](#2-3-2-user-task-matrix)
  - [2.3.3. User Journey Mapping](#2-3-3-user-journey-mapping)
  - [2.3.4. Empathy Mapping](#2-3-4-empathy-mapping)
- [2.4. Big Picture Event Storming](#2-4-big-picture-eventstorming)
- [2.5. Ubiquitous Language](#2-5-ubiquitous-language)

---

## [Capítulo III: Requirements Specification](#3-requirements-specification)

- [3.1. User Stories](#3-1-user-stories)
- [3.2. Impact Mapping](#3-2-impact-mapping)
- [3.3. Product Backlog](#3-3-product-backlog)

---

## [Capítulo IV: Product Design](#4-product-design)

- [4.1. Style Guidelines](#4-1-style-guidelines)
  - [4.1.1. General Style Guidelines](#4-1-1-general-style-guidelines)
  - [4.1.2. Web Style Guidelines](#4-1-2-web-style-guidelines)
- [4.2. Information Architecture](#4-2-information-architecture)
  - [4.2.1. Organization Systems](#4-2-1-organization-systems)
  - [4.2.2. Labeling Systems](#4-2-2-labeling-systems)
  - [4.2.3. SEO Tags and Meta Tags](#4-2-3-seo-tags-meta-tags)
  - [4.2.4. Searching Systems](#4-2-4-searching-systems)
  - [4.2.5. Navigation Systems](#4-2-5-navigation-systems)
- [4.3. Landing Page UI Design](#4-3-landing-page-ui-design)
  - [4.3.1. Landing Page Wireframe](#4-3-1-landing-page-wireframe)
  - [4.3.2. Landing Page Mock-up](#4-3-2-landing-page-mock-up)
- [4.4. Web Applications UX/UI Design](#4-4-web-applications-ux-ui-design)
  - [4.4.1. Web Applications Wireframes](#4-4-1-web-applications-wireframes)
  - [4.4.2. Web Applications Wireflow Diagrams](#4-4-2-web-applications-wireflow-diagrams)
  - [4.4.3. Web Applications Mock-ups](#4-4-3-web-applications-mock-ups)
  - [4.4.4. Web Applications User Flow Diagrams](#4-4-4-web-applications-user-flow-diagrams)
- [4.5. Web Applications Prototyping](#4-5-web-applications-prototyping)
- [4.6. Domain-Driven Software Architecture](#4-6-domain-driven-software-architecture)
  - [4.6.1. Design-Level Event Storming.](#4-6-1-design-level-eventstorming)
  - [4.6.2. Software Architecture Context Diagram](#4-6-2-software-architecture-context-diagram)
  - [4.6.3. Software Architecture Container Diagrams](#4-6-3-software-architecture-container-diagrams)
  - [4.6.4. Software Architecture Components Diagrams](#4-6-4-software-architecture-components-diagrams)
- [4.7. Software Object-Oriented Design](#4-7-software-object-oriented-design)
  - [4.7.1. Class Diagrams](#4-7-1-class-diagrams)
- [4.8. Database Design](#4-8-database-design)
  - [4.8.1. Database Diagram](#4-8-1-database-diagrams)

---

## [Capítulo V: Product Implementation, Validation & Deployment](#product-implementation-validation-deployment)

- [5.1. Software Configuration Management](#5-1-software-configuration-management)
  - [5.1.1. Software Development Environment Configuration](#5-1-1-software-development-environment-configuration)
  - [5.1.2. Source Code Management](#5-1-2-source-code-management)
  - [5.1.3. Source Code Style Guide & Conventions](#5-1-3-source-code-style-guide-conventions)
  - [5.1.4. Software Deployment Configuration](#5-1-4-software-deployment-configuration)
- [5.2. Landing Page, Services & Applications Implementation](#5-2-landing-page-services-applications-implementation)
  - [5.2.1. Sprint 1](#5-2-1-sprint-1)
    - [5.2.1.1. Sprint Planning 1](#5-2-1-1-sprint-planning-1)
    - [5.2.1.2. Aspect Leaders and Collaborators](#5-2-1-2-aspect-leaders-and-collaborators)
    - [5.2.1.3. Sprint Backlog 1](#5-2-1-3-sprint-backlog-1)
    - [5.2.1.4. Development Evidence for Sprint Review](#5-2-1-4-development-evidence-for-sprint-review)
    - [5.2.1.5. Execution Evidence for Sprint Review](#5-2-1-5-execution-evidence-for-sprint-review)
    - [5.2.1.6. Services Documentation Evidence for Sprint Review](#5-2-1-6-services-documentation-evidence-for-sprint-review)
    - [5.2.1.7. Software Deployment Evidence for Sprint Review](#5-2-1-7-software-deployment-evidence-for-sprint-review)
    - [5.2.1.8. Team Collaboration Insights during Sprint](#5-2-1-8-team-collaboration-insights-during-sprint)
  - [5.2.2. Sprint 2](#5-2-2-sprint-2)
      - [5.2.2.1. Sprint Planning 2](#5-2-2-1-sprint-planning-2)
      - [5.2.2.2. Aspect Leaders and Collaborators](#5-2-2-2-aspect-leaders-and-collaborators)
      - [5.2.2.3. Sprint Backlog 2](#5-2-2-3-sprint-backlog-2)
      - [5.2.2.4. Development Evidence for Sprint Review](#5-2-2-4-development-evidence-for-sprint-review)
      - [5.2.2.5. Execution Evidence for Sprint Review](#5-2-2-5-execution-evidence-for-sprint-review)
      - [5.2.2.6. Services Documentation Evidence for Sprint Review](#5-2-2-6-services-documentation-evidence-for-sprint-review)
      - [5.2.2.7. Software Deployment Evidence for Sprint Review](#5-2-2-7-software-deployment-evidence-for-sprint-review)
      - [5.2.2.8. Team Collaboration Insights during Sprint](#5-2-2-8-team-collaboration-insights-during-sprint)
  - [5.2.3. Sprint 3](#5-2-3-sprint-3)
      - [5.2.3.1. Sprint Planning 3](#5-2-3-1-sprint-planning-3)
      - [5.2.3.2. Aspect Leaders and Collaborators](#5-2-3-2-aspect-leaders-and-collaborators)
      - [5.2.3.3. Sprint Backlog 3](#5-2-3-3-sprint-backlog-3)
      - [5.2.3.4. Development Evidence for Sprint Review](#5-2-3-4-development-evidence-for-sprint-review)
      - [5.2.3.5. Execution Evidence for Sprint Review](#5-2-3-5-execution-evidence-for-sprint-review)
      - [5.2.3.6. Services Documentation Evidence for Sprint Review](#5-2-3-6-services-documentation-evidence-for-sprint-review)
      - [5.2.3.7. Software Deployment Evidence for Sprint Review](#5-2-3-7-software-deployment-evidence-for-sprint-review)
      - [5.2.3.8. Team Collaboration Insights during Sprint](#5-2-3-8-team-collaboration-insights-during-sprint)
- [5.3. Validation Interviews](#5-3-validation-interviews)
  - [5.3.1. Diseño de Entrevistas](#5-3-1-diseno-de-entrevistas)
  - [5.3.2. Registro de Entrevistas](#5-3-2-registro-de-entrevistas)
  - [5.3.3. Evaluaciones según heurísticas](#5-3-3-evaluaciones-segun-heuristicas)
- [5.4. Video About-the-Product](#5-4-video-about-the-product)

---

## [Conclusiones](#conclusiones-y-recomendaciones)

- [Conclusiones y recomendaciones](#conclusiones-y-recomendaciones)
- [Video About-the-Team](#video-about-the-team)



## [Bibliografía](#bibliografia)

---

## [Anexos](#anexos)

# ABET – EAC - Student Outcome 5


Criterio: La capacidad de funcionar efectivamente en un equipo cuyos miembros 
juntos proporcionan liderazgo, crean un entorno de colaboración e inclusivo, 
establecen objetivos, planifican tareas y cumplen objetivos.

En el siguiente cuadro se describe las acciones realizadas y enunciados de 
conclusiones por parte del grupo, que permiten sustentar el haber alcanzado el logro 
del ABET – EAC - Student Outcome 5



| Criterio específico | Acciones realizadas | Conclusiones |
| :---- | :---- | :---- |
| **Trabaja en equipo para proporcionar liderazgo en forma conjunta.** | **Eduardo Martín Guillen Chavez**<br>**AV1:** Lideró la definición arquitectónica desarrollando el Big Picture Event Storming, los diagramas C4 y la Domain Driving Architecture. Además, orientó la visión del producto colaborando en el needfinding, la task matrix y el Ubiquitous Language, participando también en el video del equipo.<br>**TB1:** Lideró el desarrollo de los Bounded Contexts "Alert and Risk Evaluation" y "Monitoring Asset and Deployement". Apoyó activamente en el Sprint 2 y en las correcciones conjuntas del informe.<br><br>**Pancorbo Amorós, Italo Raul**<br>**AV1:** Ejerció el rol de Team Leader gestionando la organización de ramas y merges del repositorio. Guió el diseño técnico mediante el desarrollo de diagramas ERD y de clase, y coordinó esfuerzos colaborando en el Capítulo 1, Capítulo V, las User Stories (US), el Ubiquitous Language, además de realizar 1 entrevista y participar en el video.<br>**TB1:** Mantuvo su rol de Team Leader. Lideró el desarrollo técnico de los Bounded Contexts "Project Road Site Management", "Environmental Monitoring" y "Commercial and Sucription Management". Además, colaboró en el Sprint 2 y en las correcciones del informe.<br><br>**Román López, Miguel Ángel Junior**<br>**AV1:** Lideró la ejecución técnica y visual inicial colaborando estrechamente con el desarrollo de los Mockups y wireframes, y responsabilizándose por el despliegue de la landing page.<br>**TB1:** Asumió el liderazgo del Bounded Context "Incident and Remediation Management", contribuyendo también al Sprint 2 y a las correcciones del informe.<br><br>**Taza Curay, Eduardo Miguel**<br>**AV1:** Apoyó en la dirección del diseño de interfaces colaborando en el Figma y en el repositorio de la landing page. Aportó a la investigación y documentación desarrollando 2 entrevistas, colaborando en el Capítulo V y participando en el video.<br>**TB1:** Lideró el desarrollo del Bounded Context "Compliance and Reporting". Apoyó en las tareas del Sprint 2 y en el levantamiento de correcciones del informe.<br><br>**Andy Alfredo Hipolito Salcedo Muñoz**<br>**AV1:** Dirigió la investigación de mercado mediante el desarrollo de competidores y análisis competitivo. Lideró la redacción del Capítulo 1 y Capítulo 3, desarrolló 1 entrevista y colaboró en la task matrix, además de participar en el video.<br>**TB1:** Se encargó de liderar el Bounded Context "IAM", sumado a su colaboración en el desarrollo del Sprint 2 y la corrección general del informe.<br><br>**AV2:** Italo Pancorbo organizó la planificación y lideró la integración de proyectos, frontend y despliegue; Miguel Roman implementó la base de servicios y los contextos de identidad, activos, monitoreo e incidencias; Eduardo Guillen integró los contextos comercial, proyectos, alertas y cumplimiento y publicó la referencia Scalar; Eduardo Taza desarrolló la base de cumplimiento y reportes; Andy Salcedo desarrolló la base de alertas. Aportes trazados en las ramas y commits del Sprint 3.<br><br>**TB2:** El liderazgo del Sprint 4 se distribuyó por especialidad: Eduardo Guillen trabajó en evidencia de campo, comentarios de incidencias y proyectos/frentes (US22, US36 y US43), además de mejorar la landing page con Miguel Roman. Italo Pancorbo coordinó la integración del frontend, la navegación de alertas e incidencias, la guía de PK y los frentes (US16, US18, US30 y US43), y realizó el despliegue junto con Eduardo Taza. Miguel Roman asumió invitaciones, permisos de proyectos y JWT (US25, US26 y US41). Eduardo Taza trabajó en reportes ambientales y PDF (US24, US53 y US54). Andy Salcedo gestionó el tablero Trello y las tareas de alertas, incidencias y umbrales (US16, US17, US18 y US45).| **AV1:** Durante el primer avance (AV1), el equipo Kaimán demostró un claro liderazgo compartido para el desarrollo del producto EcoRoad. Cada miembro asumió el liderazgo en áreas clave según sus fortalezas: arquitectura de software, gestión de repositorio, diseño de interfaces (Figma/Mockups) y análisis de mercado/competencia. La correcta organización de ramas bajo la guía del Team Leader y la toma de decisiones conjuntas en artefactos críticos como el Event Storming y el Ubiquitous Language reflejan un esfuerzo coordinado donde todos aportaron al direccionamiento del proyecto y cumplieron sus responsabilidades a tiempo y con calificación perfecta.<br><br>**TB1:** Durante el Trabajo Parcial (TB1), el equipo mantuvo la constancia en el liderazgo compartido. Se delegaron responsabilidades específicas de arquitectura mediante la asignación de Bounded Contexts a cada integrante, permitiendo que todos lideraran una porción crítica del sistema de forma equitativa. La colaboración unánime en el desarrollo del Sprint 2 y en las correcciones del informe refleja un gran trabajo conjunto bajo la gestión continua del Team Leader.<br><br>**AV2:** El Sprint 3 muestra liderazgo técnico distribuido y una integración conjunta de los componentes. La atribución se basa en entregables y commits documentados, no en un conteo de commits como medida de desempeño.<br><br>**TB2:** La distribución de responsabilidades permitió coordinar seguridad, proyectos, monitoreo y reportes en una misma entrega. El informe de participación registra el cumplimiento a tiempo de los cinco integrantes; el tablero del Sprint 4 muestra diez tarjetas en Done. Estas evidencias respaldan el liderazgo compartido, sin equiparar el estado del tablero con la validación completa de cada criterio funcional. |
| **Crea un entorno colaborativo e inclusivo, establece metas, planifica tareas y cumple objetivos.** | **Eduardo Martín Guillen Chavez**<br>**AV1:** Fomentó la integración de los requisitos del usuario con la arquitectura técnica cumpliendo con sus tareas de needfinding y diagramas en los plazos establecidos. Su participación en el video evidenció su compromiso con las dinámicas integradoras del grupo.<br>**TB1:** Cumplió a tiempo y con máxima calificación (20) sus metas de desarrollo de Bounded Contexts, colaborando asertivamente en las correcciones y el Sprint 2.<br><br>**Pancorbo Amorós, Italo Raul**<br>**AV1:** Planificó el entorno de trabajo colaborativo al establecer el flujo de control de versiones (ramas y merges) para el equipo. Cumplió los objetivos técnicos y documentales asignados, facilitando un entorno donde se pudieron integrar las entrevistas y las User Stories de manera fluida.<br>**TB1:** Logró cumplir a tiempo con sus tres Bounded Contexts asignados y apoyó proactivamente en el Sprint 2, obteniendo nota de 20.<br><br>**Román López, Miguel Ángel Junior**<br>**AV1:** Estableció y cumplió sus metas operativas logrando el despliegue funcional de la landing page. Creó un entorno de trabajo conjunto al colaborar directamente en los wireframes y mockups necesarios para el avance del grupo.<br>**TB1:** Logró todos sus objetivos a tiempo con calificación de 20, demostrando compromiso con su asignación documental y apoyando al equipo en el Sprint 2.<br><br>**Taza Curay, Eduardo Miguel**<br>**AV1:** Apoyó activamente a sus compañeros colaborando en repositorios compartidos y herramientas de diseño cooperativo como Figma. Cumplió su meta de recopilación de datos al realizar 2 entrevistas a tiempo y colaboró en la redacción del Capítulo V.<br>**TB1:** Fomentó un entorno colaborativo al cumplir oportunamente con sus entregables y apoyar transversalmente a sus compañeros en el Sprint 2 y en el informe (alcanzando calificación de 20).<br><br>**Andy Alfredo Hipolito Salcedo Muñoz**<br>**AV1:** Planificó y cumplió oportunamente con la entrega documental estructurando los Capítulos 1 y 3. Mantuvo una actitud colaborativa apoyando en la task matrix, realizando su entrevista correspondiente y uniéndose a sus compañeros en la grabación del video.<br>**TB1:** Cumplió puntualmente con sus responsabilidades asignadas (nota 20), integrándose al esfuerzo común del equipo para solventar las correcciones del informe y avanzar el Sprint 2.<br><br>**AV2:** Los cinco integrantes asistieron a la planificación del 13/10/2026 por Discord. El equipo fijó como meta sustituir la API simulada por servicios reales, persistir en MySQL y publicar la solución integrada. El tablero de Trello registra 13 tareas en Done; las capturas muestran frontend, backend y MySQL desplegados en Railway.<br><br>**TB2:** Los cinco integrantes participaron en la creación del Canva y la realización del video; el backlog asignó la validación integral al equipo. Andy Salcedo organizó las tareas en el tablero Trello; Italo Pancorbo y Eduardo Taza colaboraron en el despliegue; Eduardo Guillen y Miguel Roman mejoraron la landing page. El informe de participación TB2 marca a los cinco como cumplidos a tiempo y les asigna 20. | **AV1:** El equipo logró consolidar un entorno inclusivo y orientado al cumplimiento de metas, evidenciado en la calificación máxima obtenida por todos los integrantes debido a la entrega puntual de sus asignaciones. La planificación de tareas fue efectiva, permitiendo que responsabilidades complejas —como el despliegue web, la elaboración de diagramas C4 y el desarrollo documental— se integraran exitosamente mediante una correcta gestión de repositorio. La activa participación de todo el equipo en las entrevistas, el diseño colaborativo en Figma y la grabación conjunta del video demuestran un fuerte compromiso con el trabajo en equipo y los objetivos del AV1.<br><br>**TB1:** Se mantuvo un entorno altamente productivo y colaborativo, logrando que el 100% de los integrantes cumpliera "a tiempo" con las responsabilidades planificadas. Esto se reflejó en la calificación perfecta unánime (20) para la entrega del TB1, evidenciando un firme compromiso con los plazos, la mejora continua grupal (mediante las correcciones en el informe) y el soporte mutuo para la ejecución del Sprint 2.<br><br>**AV2:** La reunión, el tablero y los despliegues respaldan la planificación y la entrega técnica compartida. Las estimaciones, el acta de retrospectiva y la validación de todos los escenarios de usuario siguen pendientes; por ello no se presentan como resultados concluidos.<br><br>**TB2:** El reparto de tareas, el trabajo conjunto en Canva y video, el despliegue compartido y las diez tarjetas en Done muestran coordinación y cumplimiento de las metas registradas para la entrega. Permanecen por documentar las pruebas completas entre empresas y roles, el cotejo de los PDF y el acta de retrospectiva; no se presentan como concluidos. |

## Conclusiones y recomendaciones

EcoRoad cuenta con una versión integrada publicada: landing en GitHub Pages y aplicación, servicios y MySQL en Railway. La documentación de la API se puede consultar mediante Scalar. La integración permitió registrar y consultar datos de un proyecto vial de demostración. Se recomienda completar la prueba documentada del recorrido de usuario, incluida la comprobación después de cerrar y volver a iniciar sesión, y cotejar con Trello las estimaciones y el cierre de retrospectiva.

## Video About-the-Team

[Video About-the-Team compartido por el equipo en OneDrive](https://1drv.ms/v/c/113B281D1AF386CE/IQB5KqFx_XRURaeJLGk7sAr1AX5Oh7KdfaC7RzaxM6KVjc8?e=Oswkob).

## Bibliografía

- GitHub. (s. f.). *Getting started with GitHub Pages*. GitHub Docs. https://docs.github.com/en/pages/getting-started-with-github-pages
- Microsoft. (s. f.). *Overview of ASP.NET Core*. Microsoft Learn. https://learn.microsoft.com/en-us/aspnet/core/introduction-to-aspnet-core
- Microsoft. (s. f.). *Entity Framework Core*. Microsoft Learn. https://learn.microsoft.com/en-us/ef/core/
- Nielsen, J. (1994; revisado en 2024). *10 usability heuristics for user interface design*. Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/
- OpenAPI Initiative. (s. f.). *OpenAPI Specification*. https://spec.openapis.org/oas/
- Oracle. (s. f.). *MySQL 8.4 Reference Manual*. https://dev.mysql.com/doc/refman/8.4/en/
- Railway. (s. f.). *Deployments*. Railway Docs. https://docs.railway.com/deployments
- Vite. (s. f.). *Getting started*. https://vite.dev/guide/
- Vue.js. (s. f.). *Introduction*. https://vuejs.org/guide/introduction

## Anexos de AV2 y TB2
<a id="anexos"></a>

| Anexo | Evidencia | Enlace |
| :--- | :--- | :--- |
| A1 | Tablero y estado de las 13 tareas del Sprint 3 | [Trello — Sprint 3 EcoRoad](https://trello.com/invite/b/6af96cc3b31b2f3ac6f7858d/ATTI06b3af4493183313e4c1b7fd9cdafe8cD3C2DA79/sprint-3-ecoroad) |
| A2 | Landing Page publicada | [EcoRoad en GitHub Pages](https://aplicaciones-web-1asi0730-2620-8130.github.io/EcoRoad-LandingPage/) |
| A3 | Aplicación web integrada | [EcoRoad en Railway — enlace vigente](https://ecoroad-frontend-production-b8da08f5.up.railway.app/iam/login) |
| A4 | Documentación de servicios | [EcoRoad API en Scalar — enlace vigente](https://ecoroad-back-end-production-64e7b87a.up.railway.app/scalar/#description/introduction) |
| A5 | Presentación del producto | [Video About-the-Product](https://1drv.ms/u/c/113B281D1AF386CE/IQDXJvOAgkOKTq1vVjRrzu_YAdsxD2o1nmj0KN3a8zEGrZE?e=CgGgNs) |
| A6 | Presentación del equipo | [Video About-the-Team](https://1drv.ms/v/c/113B281D1AF386CE/IQB5KqFx_XRURaeJLGk7sAr1AX5Oh7KdfaC7RzaxM6KVjc8?e=Oswkob) |

### TB2 — Sprint 4

| Anexo | Evidencia | Enlace |
| :--- | :--- | :--- |
| B1 | Tablero actualizado: diez tarjetas en Done | [Trello — Sprint 4 EcoRoad](https://trello.com/invite/b/6b0a24e62cbadef2c6fd5dac/ATTI85db741183cb1d16c9b05b69172642ed39DD4177/sprint-4-ecoroad) · [Captura](assets/images/chapter5/Sprint4-Trello-Done.png) |
| B2 | Recorrido público: proyectos, detalle de Chilca y monitoreo | [Frontend en Railway](https://ecoroad-frontend-production-b8da08f5.up.railway.app/iam/login) · [Evidencias en Capítulo V](docs/cap5-product-implementation-validation-and-deployment.md#5-2-4-5-execution-evidence-for-sprint-review) |
| B3 | Documentación de los servicios y contratos de evidencia y reportes | [Scalar del backend](https://ecoroad-back-end-production-64e7b87a.up.railway.app/scalar/#description/introduction) · [Evidencias en Capítulo V](docs/cap5-product-implementation-validation-and-deployment.md#5-2-4-6-services-documentation-evidence-for-sprint-review) |
| B4 | Frontend, backend y MySQL en Railway | [Capturas de despliegue en Capítulo V](docs/cap5-product-implementation-validation-and-deployment.md#5-2-4-7-software-deployment-evidence-for-sprint-review) |
| B5 | Actividad de colaboradores y resumen semanal de commits | [GitHub Insights en Capítulo V](docs/cap5-product-implementation-validation-and-deployment.md#5-2-4-8-team-collaboration-insights-during-sprint) |
| B6 | Responsabilidades y cumplimiento de los cinco integrantes | Informe de participación TB2, documento del equipo |

