# 6.2. Landing Page, Services & Applications Implementation

En esta sección se explica y evidencia el proceso de implementación, pruebas, documentación y despliegue del Landing 
Page, Web Services, Web Applications, Mobile Applications y Embedded Applications que conforman la solución StorePulse.
Para esta primera etapa de desarrollo, el esfuerzo del equipo se 
concentra en la ejecución y documentación del Sprint 1 que tiene como objetivo principal la construcción y 
el despliegue de la Landing Page como primer entregable del proyecto, utilizando HTML5, CSS3 y JavaScript. De esta manera, 
se establece el canal digital inicial para presentar el modelo de negocio a los administradores de galerías comerciales
y a los inquilinos, cumpliendo con la meta técnica de implementar y desplegar exitosamente las primeras versiones del 
sitio web estático y de las Frontend Web Applications.

## 6.2.1. Sprint 1

En esta sección se registra y explica el avance de la solución StorePulse en términos de producto y trabajo 
colaborativo correspondiente al Sprint 1. Para esta primera iteración, alineada con los objetivos de evaluación. 
El esfuerzo del equipo se enfoca en establecer los cimientos digitales e informativos de 
la plataforma. De acuerdo con la priorización definida en el Product Backlog, el alcance principal de este sprint 
abarca la implementación y el despliegue de la primera versión de la Landing Page como primer entregable del
proyecto, así como el despliegue inicial de las Frontend Web Applications. A lo largo de este apartado se detallarán
las actividades realizadas por VanguardTech, abarcando la planificación de la iteración, la asignación de tareas 
en el Sprint Backlog, y las evidencias concretas de desarrollo, pruebas, ejecución, documentación de servicios 
y configuración de despliegue.

### 6.2.1.1. Sprint Planning 1

En esta sección se detallan los aspectos principales y los acuerdos definidos durante el Sprint Planning Meeting 
correspondiente al Sprint 1 del proyecto StorePulse. El objetivo de esta reunión fue establecer las bases para el 
primer ciclo de desarrollo, definiendo la capacidad del equipo (Velocity) y seleccionando las historias de usuario 
prioritarias del Product Backlog. Para este primer sprint, el equipo determinó que el mayor valor de negocio reside en 
la construcción y despliegue de la Landing Page informativo, así como en la configuración inicial del entorno para las 
Frontend Web Applications. A continuación, se presenta el cuadro resumen de la planificación, el cual incluye los datos
de la reunión, el Sprint Goal formulado bajo el enfoque recomendado enfocado en el negocio y los usuarios, y el 
esfuerzo total estimado en Story Points.

| **Sprint #** | **Sprint 1**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| :--- |:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sprint Planning Background** |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Date | 29 - 09 - 2026                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Time | 2:00 PM                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Location | Aula - 8741                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Prepared By | Araujo Ingunza, Renzo José                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Attendees (to planning meeting) | Araujo Ingunza, Renzo José / Carranza Tesén, Joaquín Enrique / Cordova Valdivia, Sebastián / Curi Marcelo, Angelo Marcio / Diaz Gutierrez, Henry Kevin / Esquivel León, Miguel Juan Diego                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Sprint n – 1 Review Summary | No aplica (al ser el primer Sprint del proyecto, no existen resultados ni feedback de un sprint previo).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Sprint n – 1 Retrospective Summary | No aplica (al ser el primer Sprint del proyecto, no existen retrospectivas previas).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Sprint Goal & User Stories** |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Sprint n Goal | **Our focus is on** providing gallery administrators and tenants with a deployed Landing Page that clearly explains the value proposition, and establishing the initial deployment of the Frontend Web Applications.<br><br>**We believe it delivers** a reliable digital channel to attract early adopters, communicate our services (features, subscription plans, and team), and test our value proposition, while setting a solid technical foundation for the development team.<br><br>**This will be confirmed when** visitors can successfully access the website to read about StorePulse's features and terms, and the frontend baseline is accessible in the cloud environment. |
| Sprint n Velocity | 12 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Sum of Story Points | 12 Story Points, correspondientes a las Visitor Stories VS-01 a VS-09 del Landing Page (1+2+2+2+1+1+1+1+1), segun la estimacion registrada en el Product Backlog de la seccion 3.3.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |


### 6.2.1.2. Aspect Leaders and Collaborators

En esta sección se presenta el Leadership-and-Collaboration Matrix (LACX) correspondiente al Sprint 1, el cual detalla 
quién asume el rol de líder (L) y quiénes actúan como colaboradores (C) para cada aspecto dentro del alcance de la 
iteración. Esta matriz tiene como fin brindar mayor claridad y efectividad en la comunicación al interior del 
equipo durante el desarrollo de las tareas planificadas.

Para este primer Sprint, el alcance funcional y técnico se ha dividido en tres aspectos principales alineados al Sprint Goal:
1. **Landing Page Implementation:** Abarca el desarrollo con HTML5, CSS3 y JavaScript del sitio web estático informativo
de StorePulse. Cabe resaltar que, por lineamientos del proyecto, todos los participantes deben colaborar activamente en 
la implementación de este aspecto.
2. **Frontend Web Applications Configuration:** Involucra la configuración inicial del entorno de desarrollo para las 
aplicaciones web (Angular) y la estructuración base del proyecto.
3. **Software Deployment & Environment Setup:** Comprende la configuración de repositorios en GitHub, estrategias de 
ramificación (GitFlow) y el despliegue inicial en la nube de la Landing Page y el entorno Frontend.

A continuación, se presenta la matriz LACX con la distribución de responsabilidades del equipo de VanguardTech:

| Team Member (Last Name, First Name) | GitHub Username | Landing Page Implementation Leader (L) / Collaborator (C) | Frontend Web Applications Configuration Leader (L) / Collaborator (C) | Software Deployment & Environment Setup Leader (L) / Collaborator (C) |
|:------------------------------------|:----------------| :---: | :---: | :---: |
| Araujo Ingunza, Renzo José          | RnArauj0        | C | C | L |
| Carranza Tesén, Joaquín Enrique     | thepima         | C | C | C |
| Cordova Valdivia, Sebastián         | Sevas04         | L | C | C |
| Curi Marcelo, Angelo Marcio         | AngeloC12       | C | C | C |
| Diaz Gutierrez, Henry Kevin         | HenryDiaz12     | C | L | C |
| Esquivel León, Miguel Juan Diego    | juandyoff       | C | C | C |

Conforme a lo indicado en el enunciado del trabajo final, la organización de líderes y colaboradores guarda relación 
directa con la selección de tasks del Sprint Backlog presentada en la sección siguiente: cada aspecto cuenta con un 
líder responsable de su integración, y la totalidad del equipo participa como colaborador en la implementación del 
Landing Page.

### 6.2.1.3. Sprint Backlog 1

En esta sección se presenta el Sprint Backlog correspondiente al Sprint 1, el cual refleja la organización 
detallada de las tareas necesarias para cumplir con el Sprint Goal. El principal objetivo de esta 
iteración es proveer a los administradores de galerías e inquilinos, una Landing Page desplegado que 
comunique la propuesta de valor de StorePulse de forma diferenciada, además de establecer el entorno y 
despliegue inicial de las aplicaciones Frontend.

A continuación, se presenta una captura del tablero de control utilizado (Trello), junto con el enlace 
público para su revisión. Posteriormente, se detalla la tabla de control de estado del Sprint, 
especificando las User/Visitor Stories asignadas, las tareas (Work-Items) derivadas de su descomposición 
técnica, su estimación en horas, el responsable asignado según la matriz LACX y el estado de avance.
![trello-sprint-1.png](../../assets/sprints/trello-sprint-1.png)

https://trello.com/b/ZAyHEpKs 

**Sprint # 1**

| Story Id | Story Title | Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status (To-do / In-Process / To-Review / Done) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| VS-01 | Conocer el propósito de StorePulse| TSK-01 | Diseño de Header y Hero Section | Maquetar la sección principal (Hero) del Landing Page en HTML/CSS. | 3 | Cordova Valdivia, Sebastián | Done |
| VS-02 | Conocer los beneficios según segmento | TSK-02 | Maquetación de Sección de Beneficios | Construir la sección de beneficios diferenciando la propuesta de valor para cada segmento. | 4 | Cordova Valdivia, Sebastián | Done |
| VS-03 | Conocer el funcionamiento de la solución | TSK-03 | Implementación de Sección "Cómo Funciona" | Diseñar la sección que explica el flujo de la plataforma con iconos y descripciones, incluyendo el contenido alternativo en texto e imágenes. | 3 | Curi Marcelo, Angelo Marcio | Done |
| VS-04 | Conocer los planes de suscripción | TSK-04 | Diseño de Pricing Table | Crear la tabla de precios estática mostrando los planes de suscripción. | 4 | Curi Marcelo, Angelo Marcio | Done |
| VS-05 | Resolver dudas frecuentes| TSK-05 | Desarrollo de Acordeón FAQ | Implementar una sección interactiva de preguntas frecuentes con JavaScript, cubriendo instalación, costo y funcionamiento. | 3 | Carranza Tesén, Joaquín Enrique | Done |
| VS-06 | Acceder o registrarse en la plataforma | TSK-06 | Integración de botones de redirección | Configurar botones de Sign In y Sign Up hacia las rutas iniciales de la plataforma. | 2 | Diaz Gutierrez, Henry Kevin | Done |
| VS-07 | Conocer al equipo de StorePulse | TSK-07 | Creación de Sección "About Us" | Maquetar la sección del equipo incluyendo las fotografías, nombres y roles. | 2 | Carranza Tesén, Joaquín Enrique | Done |
| VS-08 | Consultar los términos de servicio | TSK-08 | Maquetación de Terms of Service | Crear el archivo HTML para los Términos de Servicio y enlazarlo en el footer. | 2 | Esquivel León, Miguel Juan Diego | Done |
| VS-09 | Consultar la política de privacidad | TSK-09 | Maquetación de Privacy Policy | Crear el archivo HTML para la Política de Privacidad y enlazarlo en el footer. | 2 | Esquivel León, Miguel Juan Diego | Done |
| - | Constraint Técnico | TSK-10 | Configuración de Repositorios en GitHub | Crear repositorios para el proyecto aplicando GitFlow y convenciones iniciales. | 2 | Araujo Ingunza, Renzo José | Done |
| - | Constraint Técnico | TSK-11 | Configuración base de Angular | Inicializar el proyecto Angular, configurando el ruteo base y dependencias de arquitectura. | 4 | Diaz Gutierrez, Henry Kevin | Done |
| - | Constraint Técnico | TSK-12 | Despliegue en la Nube | Desplegar el Landing Page y el entorno base de la Web App en el hosting de nube elegido. | 3 | Araujo Ingunza, Renzo José | Done |

El esfuerzo total estimado asciende a **34 horas**, distribuidas entre los seis integrantes del equipo: Cordova Valdivia 
(7 h), Curi Marcelo (7 h), Diaz Gutierrez (6 h), Araujo Ingunza (5 h), Carranza Tesén (5 h) y Esquivel León (4 h).

### 6.2.1.4. Development Evidence for Sprint Review

En esta sección se explica y presenta los avances en implementación con relación a los productos de la solución según
el alcance del Sprint. Durante el Sprint 1, el equipo construyó la primera versión completa del **Landing Page** de
StorePulse con HTML5, CSS3 y JavaScript, abarcando las secciones que dan respuesta a las Visitor Stories comprometidas,
y la primera versión de la **Web Application** del Gallery Administrator en Angular, organizada por Bounded Contexts:
cada integrante implementó al menos un contexto sobre una estructura común definida al inicio del Sprint.

El trabajo se organizó aplicando **GitFlow** como estrategia de ramificación —una rama `feature/` por funcionalidad o
Bounded Context, integrada a `develop`— y **Conventional Commits** como convención de mensajes, de modo que el
historial permite identificar el aporte individual de cada integrante y el tipo de cambio introducido.

Los repositorios que conforman la solución en este Sprint son los siguientes:

| Repository | Propósito | Alcance en el Sprint 1 |
| :--- | :--- | :--- |
| `VanguardTechIot/storepulse-report` | Informe académico del proyecto en formato Markdown | Documentación de los capítulos I a VI |
| `VanguardTechIot/storepulse-landing-page` | Sitio web estático informativo (HTML5, CSS3, JavaScript) | Versión 1.0.0 publicada en GitHub Pages |
| `VanguardTechIot/storepulse-web-application` | Aplicación web del Gallery Administrator (Angular) | Versión 0.1.1 con nueve Bounded Contexts, publicada en Firebase Hosting |

A continuación se detallan los commits más representativos del desarrollo del Landing Page y de la Web Application.
Cuando el commit no tiene cuerpo, la columna *Commit Message Body* resume el cambio que introduce.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| VanguardTechIot/storepulse-landing-page | feature/landing-page-setup | `8fe9a06` | chore: initial commit | Creación del repositorio del Landing Page | 2026-10-08 |
| VanguardTechIot/storepulse-landing-page | feature/landing-page-setup | `b8fdac4` | feat(setup): add base layout, header, hero section and iot solutions | Header, Hero Section con la propuesta de valor y sección de soluciones IoT (VS-01, VS-03) | 2026-10-08 |
| VanguardTechIot/storepulse-landing-page | feature/landing-page-setup | `04c2619` | feat(setup): add base landing page structure, styles and interactive components | Estructura completa, estilos y componentes interactivos: beneficios, planes y preguntas frecuentes (VS-02, VS-04, VS-05) | 2026-10-08 |
| VanguardTechIot/storepulse-landing-page | feature/landing-page-setup | `7b66352` | feat(setup): add base landing page layout, styles and interactive components | Ajustes de maquetación y del comportamiento de los componentes interactivos | 2026-10-08 |
| VanguardTechIot/storepulse-landing-page | feature/landing-page-setup | `df1cb03` | feat(setup): add base landing page with resolved assets and pre-launch navigation | Recursos gráficos resueltos y navegación hacia el registro y el inicio de sesión (VS-06) | 2026-10-08 |
| VanguardTechIot/storepulse-landing-page | feature/landing-page-setup | `4a16abd` | feat(assets): add team photographs for about us section | Fotografías del equipo para la sección About Us (VS-07) | 2026-10-08 |
| VanguardTechIot/storepulse-landing-page | develop | `3c483fc` | Merge branch 'feature/landing-page-setup' into develop | Integración del Landing Page en develop | 2026-10-08 |
| VanguardTechIot/storepulse-landing-page | main | `14ddb02` | Merge branch 'release/1.0.0' into main | Publicación de la versión 1.0.0 del Landing Page (tag 1.0.0) | 2026-10-09 |
| VanguardTechIot/storepulse-web-application | feature/frontend-directory-structure | `150f23f` | feature: add .gitkeep files to maintain empty directories | Estructura inicial de directorios por Bounded Context | 2026-10-06 |
| VanguardTechIot/storepulse-web-application | feature/web-application-structure | `94fa1ec` | feature: restructure directories following the DDD statement and add localization files for English and Spanish | Estructura por capas según DDD y archivos de traducción en inglés y español | 2026-10-08 |
| VanguardTechIot/storepulse-web-application | feature/web-billing | `064ab82` | feat: add utility billing functionality | Bounded Context Utility Billing: facturas, desglose de consumo y reclamos | 2026-10-08 |
| VanguardTechIot/storepulse-web-application | feature/monitoring | `28283c6` | feat(monitoring): add monitoring domain model, infrastructure and store | Modelo de dominio, infraestructura y store de Service Execution and Monitoring | 2026-10-08 |
| VanguardTechIot/storepulse-web-application | feature/monitoring | `ffd832e` | feat(monitoring): implement monitoring views | Vistas de telemetría, alertas, consumo y reglas de monitoreo | 2026-10-08 |
| VanguardTechIot/storepulse-web-application | feature/bounded-context-iam | `43ee2e3` | feature(iam): Add entities, value-objects, commands and enums in the domain layer. | Capa de dominio de Identity and Access Management | 2026-10-08 |
| VanguardTechIot/storepulse-web-application | feature/bounded-context-iam | `1cab5cb` | feature(iam): Add guards, navigation, routes, and validators for authentication flow | Guards, rutas y validadores del inicio de sesión, registro y recuperación de contraseña | 2026-10-08 |
| VanguardTechIot/storepulse-web-application | feature/resource-asset-management | `172842b` | feat(resource-asset-management): add IoT device list view | Listado de dispositivos IoT con su estado y conectividad | 2026-10-08 |
| VanguardTechIot/storepulse-web-application | feature/resource-asset-management | `5585efe` | feat(resource-asset-management): add device deactivation and reactivation | Desactivación y reactivación de dispositivos | 2026-10-08 |
| VanguardTechIot/storepulse-web-application | feature/bounded-context-profile | `a9c867d` | feat(profile): implement ProfilesStore service for managing user profiles and subscriptions | Servicio de aplicación de Profiles and Preferences | 2026-10-08 |
| VanguardTechIot/storepulse-web-application | feature/bounded-context-profile | `08ac19a` | feat(profile): implement profile settings page with user details and subscription summary | Vista Mi perfil con los datos del usuario y el resumen de la suscripción | 2026-10-08 |
| VanguardTechIot/storepulse-web-application | feature/property-communication | `5a9c504` | feat(property-management): implement galleries, commercial units, floor layout and tenant invitations | Bounded Context Property Management | 2026-10-08 |
| VanguardTechIot/storepulse-web-application | feature/property-communication | `21eda9b` | feat(property-communication): implement conversations, tenant notifications, communication logs and tenant assignments | Bounded Context Property Communication | 2026-10-08 |
| VanguardTechIot/storepulse-web-application | feature/subscriptions-payments | `4d60482` | feat(subscriptions): add subscription status, plan catalog and payment history views | Estado de la suscripción, catálogo de planes e historial de pagos | 2026-10-09 |
| VanguardTechIot/storepulse-web-application | feature/subscriptions-payments | `522c502` | feat(subscriptions): add checkout with simulated payment gateway | Checkout con pasarela de pago simulada | 2026-10-09 |
| VanguardTechIot/storepulse-web-application | feature/dashboard-analytics | `9e6696c` | feat(analytics): add kpi card, consumption chart and notification item components | Componentes del dashboard consolidado y del centro de notificaciones | 2026-10-09 |
| VanguardTechIot/storepulse-web-application | release/v0.1.0 | `a2c49c6` | chore(release): bump version to 0.1.0 | Preparación de la versión 0.1.0 | 2026-10-09 |
| VanguardTechIot/storepulse-web-application | main | `bca724e` | Merge branch 'release/v0.1.0' into main | Publicación de la versión 0.1.0 de la Web Application (tag v0.1.0) | 2026-10-09 |
| VanguardTechIot/storepulse-web-application | hotfix/v0.1.1 | `9e23e4a` | chore(deploy): configure firebase hosting and hosted api | Configuración de Firebase Hosting y de la URL de la API en producción | 2026-10-09 |
| VanguardTechIot/storepulse-web-application | main | `9522780` | Merge branch 'hotfix/v0.1.1' | Publicación del hotfix 0.1.1 desplegado en Firebase (tag v0.1.1) | 2026-10-09 |

El historial completo puede consultarse en cada repositorio con `git log --format="%h | %s | %ad" --date=short`.

### 6.2.1.5. Testing Suite Evidence for Sprint Review

En esta sección se explica y presenta el conjunto de tests automatizados elaborados durante el Sprint 1, relacionados 
con las historias especificadas en el Sprint.

Dado que el alcance de esta primera iteración comprende únicamente el **Landing Page** —un sitio web estático sin 
Web Services asociados—, la suite de pruebas se concentra en **Acceptance Tests bajo el enfoque BDD**, elaborados con 
archivos `.feature` en lenguaje **Gherkin** y sus correspondientes archivos de *Steps* en JavaScript, ejecutados con 
**Cucumber.js y Playwright**. Los *Unit Tests* e *Integration Tests* de Web Services se incorporarán a partir del 
Sprint 2, cuando se implementen los primeros endpoints de la REST API.

Los escenarios Gherkin se derivan directamente de los Criterios de Aceptación redactados para cada Visitor Story en la 
sección 3.1 del presente informe, lo que garantiza la trazabilidad entre la especificación de requisitos y la 
verificación automatizada.

#### a) Relación de tests diseñados

| Test Id | Tipo | Archivo | Related Story | Escenario de aceptación | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| AT-01 | Acceptance (BDD) | `value-proposition.feature` | VS-01 | Propósito de StorePulse | Pass |
| AT-02 | Acceptance (BDD) | `value-proposition.feature` | VS-01 | Adaptación a dispositivos móviles | Pass |
| AT-03 | Acceptance (BDD) | `segmented-benefits.feature` | VS-02 | Beneficios según perfil | Pass |
| AT-04 | Acceptance (BDD) | `segmented-benefits.feature` | VS-02 | Beneficios generales | Pass |
| AT-05 | Acceptance (BDD) | `how-it-works.feature` | VS-03 | Visualización del funcionamiento | Pass |
| AT-06 | Acceptance (BDD) | `how-it-works.feature` | VS-03 | Contenido alternativo | Pass |
| AT-07 | Acceptance (BDD) | `subscription-plans.feature` | VS-04 | Consulta de planes | Pass |
| AT-08 | Acceptance (BDD) | `faq.feature` | VS-05 | Consulta de preguntas frecuentes | Pass |
| AT-09 | Acceptance (BDD) | `platform-access.feature` | VS-06 | Acceso al registro | Pass |
| AT-10 | Acceptance (BDD) | `platform-access.feature` | VS-06 | Acceso al inicio de sesión | Pass |
| AT-11 | Acceptance (BDD) | `about-team.feature` | VS-07 | Información del equipo | Pass |
| AT-12 | Acceptance (BDD) | `legal-documents.feature` | VS-08 | Consulta de los términos | Pass |
| AT-13 | Acceptance (BDD) | `legal-documents.feature` | VS-09 | Consulta de la política de privacidad | Pass |

**Cobertura:** 13 de los 13 escenarios de aceptación definidos para las Visitor Stories VS-01 a VS-09, equivalente al 
**100 % del alcance funcional comprometido** en el Sprint.

#### b) Archivos .feature (Gherkin)

```gherkin
# features/value-proposition.feature
# Relacionado con VS-01 - Conocer el propósito de StorePulse
Característica: Comunicación de la propuesta de valor
  Como visitante
  Quiero conocer el propósito de StorePulse
  Para entender qué problema de mi galería puede solucionar

  Escenario: Propósito de StorePulse
    Dado que el visitante accede al sitio web estático
    Cuando llega a la sección principal
    Entonces visualiza una descripción clara del propósito de la plataforma

  Escenario: Adaptación a dispositivos móviles
    Dado que el visitante navega por primera vez
    Cuando accede desde un dispositivo móvil
    Entonces la sección principal se adapta correctamente al tamaño de pantalla
```

```gherkin
# features/segmented-benefits.feature
# Relacionado con VS-02 - Conocer los beneficios según segmento
Característica: Beneficios diferenciados por segmento
  Como visitante
  Quiero conocer los beneficios diferenciados por segmento
  Para evaluar el valor que aporta según mi rol

  Esquema del escenario: Beneficios según perfil
    Dado que el visitante accede a la sección de beneficios
    Cuando selecciona su tipo de perfil "<perfil>"
    Entonces visualiza los beneficios correspondientes a ese rol
    Ejemplos:
      | perfil        |
      | administrador |
      | inquilino     |

  Escenario: Beneficios generales
    Dado que el visitante no selecciona ningún perfil
    Cuando navega la sección
    Entonces visualiza los beneficios generales aplicables a ambos segmentos
```

```gherkin
# features/how-it-works.feature
# Relacionado con VS-03 - Conocer el funcionamiento de la solución
Característica: Explicación del funcionamiento de la solución
  Como visitante
  Quiero conocer cómo funciona StorePulse
  Para comprender cómo se relacionan el monitoreo, las alertas y el consumo

  Escenario: Visualización del funcionamiento
    Dado que el visitante accede a la sección "Cómo funciona"
    Cuando revisa el contenido
    Entonces visualiza un video explicativo con el flujo del producto

  Escenario: Contenido alternativo
    Dado que el visitante no puede reproducir el video
    Cuando la conexión es lenta
    Entonces se muestra una versión alternativa en texto e imágenes
```

```gherkin
# features/subscription-plans.feature
# Relacionado con VS-04 - Conocer los planes de suscripción
Característica: Consulta de planes de suscripción
  Como visitante administrador
  Quiero conocer los planes de suscripción disponibles
  Para evaluar el costo de implementar StorePulse en mi galería

  Escenario: Consulta de planes
    Dado que el visitante accede a la sección de planes
    Cuando revisa las opciones
    Entonces visualiza el precio, la cantidad de locales cubiertos y los beneficios de cada plan
```

```gherkin
# features/faq.feature
# Relacionado con VS-05 - Resolver dudas frecuentes
Característica: Resolución de dudas frecuentes
  Como visitante
  Quiero acceder a una sección de preguntas frecuentes
  Para resolver dudas antes de decidir registrarme

  Esquema del escenario: Consulta de preguntas frecuentes
    Dado que el visitante tiene una duda sobre "<tema>"
    Cuando accede a la sección de FAQ
    Entonces encuentra la respuesta correspondiente a ese tema
    Ejemplos:
      | tema           |
      | instalación    |
      | costo          |
      | funcionamiento |
```

```gherkin
# features/platform-access.feature
# Relacionado con VS-06 - Acceder o registrarse en la plataforma
Característica: Acceso y registro en la plataforma
  Como visitante
  Quiero acceder al registro o inicio de sesión desde el sitio web
  Para comenzar a usar StorePulse

  Escenario: Acceso al registro
    Dado que el visitante decide convertirse en usuario
    Cuando presiona el botón de registro
    Entonces es redirigido al formulario de registro de la plataforma

  Escenario: Acceso al inicio de sesión
    Dado que el visitante ya tiene cuenta
    Cuando presiona "Iniciar sesión"
    Entonces es redirigido al formulario de login
```

```gherkin
# features/about-team.feature
# Relacionado con VS-07 - Conocer al equipo de StorePulse
Característica: Presentación del equipo
  Como visitante
  Quiero conocer al equipo detrás de StorePulse
  Para conocer quiénes desarrollan y respaldan la solución

  Escenario: Información del equipo
    Dado que el visitante accede a la sección "Nuestro equipo"
    Cuando consulta la información disponible
    Entonces se muestran los integrantes del equipo y sus respectivos roles
```

```gherkin
# features/legal-documents.feature
# Relacionado con VS-08 y VS-09 - Documentos legales
Característica: Consulta de documentos legales
  Como visitante
  Quiero consultar los términos de servicio y la política de privacidad
  Para conocer las condiciones de uso y el tratamiento de mis datos

  Escenario: Consulta de los términos de servicio
    Dado que el visitante se encuentra en el sitio web
    Cuando accede a la sección "Términos de Servicio"
    Entonces puede visualizar las condiciones y reglas aplicables al uso de StorePulse

  Escenario: Consulta de la política de privacidad
    Dado que el visitante se encuentra en el sitio web
    Cuando accede a la sección "Política de Privacidad"
    Entonces puede visualizar la información relacionada con el tratamiento y protección de sus datos personales
```

#### 6.2.1.6. Execution Evidence for Sprint Review

![evidence1.png](../../assets/execution_team/evidence1.png)

![evidence2.png](../../assets/execution_team/evidence2.png)

![evidence3.png](../../assets/execution_team/evidence3.png)

![evidence4.png](../../assets/execution_team/evidence4.png)

#### 6.2.1.7. Services Documentation Evidence for Sprint Review

Este sprint 1 solo trata la implementación del landing page, por lo
que no hay un servicio adicinal.

#### 6.2.1.8. Software Deployment Evidence for Sprint Review.

El despliegue del Landing Page se realizó a través de GitHub pages. El
link de nuestra Landing Page es el siguiente:

Link:
[<u>https://vanguardtechiot.github.io/storepulse-landing-page/</u>](https://vanguardtechiot.github.io/storepulse-landing-page/)

##### Despliegue del frontend web

Para publicar la aplicación, se configuró Firebase Hosting en el proyecto de Firebase `storepulse-web-app` y se utilizó Firebase CLI desde la carpeta del proyecto frontend. La aplicación se compiló para producción y los archivos generados se publicaron en Firebase Hosting.

El proceso realizado fue el siguiente:

1. Se instaló y utilizó Firebase CLI para administrar el despliegue desde la terminal.
2. Se inició sesión en Firebase CLI con una cuenta autorizada.
3. Se inicializó Firebase Hosting en el proyecto local y se guardó su configuración.
4. Se generó la compilación de producción de la aplicación Angular.
5. Se ejecutó `firebase deploy --only hosting` para publicar los archivos compilados.
6. Se verificó la finalización del despliegue y se abrió la URL pública para comprobar el acceso al frontend.

link:
[<u>https://storepulse-web-app.web.app</u>](https://storepulse-web-app.web.app)

##### Evidencias del proceso de despliegue

La siguiente figura muestra la pantalla de configuración de Firebase Hosting, donde se indican los pasos para instalar Firebase CLI e inicializar el proyecto.

![Figura 1. Configuración de Firebase Hosting](../../assets/evidence_deployment/01-firebase-hosting-setup.jpeg)

La siguiente figura presenta la terminal del entorno de desarrollo durante la autenticación y la inicialización de Firebase en el proyecto local.

![Figura 2. Inicialización de Firebase CLI](../../assets/evidence_deployment/02-firebase-cli-initialization.jpeg)

La siguiente figura muestra la ejecución del comando de despliegue y el resultado exitoso reportado por Firebase CLI. La salida identifica el sitio `storepulse-web-app` y la URL pública de Hosting.

![Figura 3. Despliegue exitoso del frontend en Firebase Hosting](../../assets/evidence_deployment/03-firebase-hosting-deployment.jpeg)

La siguiente figura presenta el panel de Firebase Hosting con la versión publicada y los dominios asociados al sitio.


![Figura 4. Panel de administración de Firebase Hosting](../../assets/evidence_deployment/04-firebase-hosting-console.jpeg)

##### Verificación del frontend publicado

Después de completar el despliegue, se accedió a la aplicación mediante la URL pública `https://storepulse-web-app.web.app`. La siguiente figura muestra la pantalla de inicio de sesión cargada en el navegador, lo que permite comprobar que la ruta de acceso al frontend está disponible.

![Figura 5. Pantalla de inicio de sesión de StorePulse en producción](../../assets/evidence_deployment/05-storepulse-login-production.jpeg)

La siguiente figura corresponde al apartado de uso de Firebase Hosting. En la captura no se muestran datos de consumo en el periodo consultado; por ello, se incluye como referencia del panel de administración y no como evidencia de tráfico o uso efectivo por parte de usuarios.

![Figura 6. Métricas de uso de Firebase Hosting](../../assets/evidence_deployment/06-firebase-hosting-usage.jpeg)

Finalmente, la siguiente figura muestra el dashboard de StorePulse cargado en el navegador. Esta captura evidencia la disponibilidad visual de la interfaz principal publicada, con sus módulos de navegación, indicadores y panel de consumo.

![Figura 7. Dashboard de StorePulse en el entorno publicado](../../assets/evidence_deployment/07-storepulse-dashboard-production.jpeg)


#### 6.2.1.9. Team Collaboration Insights during Sprint.

![Team-collaborate.png](../../assets/execution_team/Team-collaborate.png)

![Team-collaborate.png](../../assets/execution_team/Team-collaborate-2.png)

## 6.2.2. Sprint 2

### 6.2.2.1. Sprint Planning 2

| Aspecto | Detalle |
| :--- | :--- |
| **Sprint** | Sprint 2 |
| **Período** | 20/10/2026 – 15/11/2026 |
| **Objetivo del Sprint (Sprint Goal)** | Implementar, integrar y desplegar de extremo a extremo la plataforma central **StorePulse Platform** (Spring Boot 4 / Java 21 / MySQL), la pasarela IoT local **StorePulse Edge** (Python / Flask / SQLite con buffering offline y analítica local), la aplicación web del administrador **StorePulse Web Application** (Angular 22 conectada a la API real en Railway, retirando `json-server`), la aplicación móvil multirol **StorePulse Mobile** (Flutter para inquilinos y administradores) y la versión `2.1.0` de **StorePulse Landing Page**, respaldado por suites de pruebas automatizadas. |
| **Historias y Tareas Planificadas** | • **IAM, Perfiles y Acceso por Rol:** `US-01`, `US-02`, `US-03`, `US-04`, `US-05`, `US-06`, `US-07`, `TS-01`, `TS-02`, `TS-03`, `TS-04` <br> • **Propiedad, Locales e Invitaciones:** `US-08`, `US-09`, `US-10`, `US-11`, `US-12`, `US-13`, `US-57`, `TS-05`, `TS-06`, `TS-07`, `TS-08`, `TS-09`, `TS-10` <br> • **Activos IoT, Monitoreo, Seguridad y Continuidad Edge:** `US-14`, `US-15`, `US-16`, `US-17`, `US-18`, `US-19`, `US-20`, `US-21`, `US-23`, `US-24`, `US-26`, `US-27`, `US-28`, `US-29`, `US-30`, `US-39`, `US-40`, `US-41`, `US-42`, `US-50`, `US-51`, `US-53`, `US-59`, `TS-11`, `TS-12`, `TS-13`, `TS-14`, `TS-15`, `TS-16`, `TS-17`, `TS-19`, `TS-20`, `TS-22`, `TS-24`, `TS-25`, `TS-26`, `TS-30`, `TS-31`, `MS-01`, `MS-02`, `MS-03`, `MS-07`, `MS-08`, `MS-09` <br> • **Facturación, Reclamos y Comunicación:** `US-31`, `US-32`, `US-33`, `US-34`, `US-35`, `US-36`, `US-37`, `US-38`, `US-49`, `TS-21`, `TS-23` <br> • **Suscripciones y Pagos:** `US-44`, `US-45`, `US-46`, `US-47`, `US-48`, `TS-27`, `TS-28` <br> • **Landing Page (Conversión, Video y Legal):** `VS-06`, `VS-08`, `VS-09`, `VS-10` |
| **Entregables Esperados** | • REST API `storepulse-platform` (`v1.0.0`) desplegada en Railway con documentación Swagger/OpenAPI habilitada.<br>• Edge API `storepulse-edge` (`v1.0.1`) con IAM para dispositivos, persistencia local SQLite, evaluación de reglas de seguridad y módulo Edge Analytics.<br>• Aplicación web `storepulse-web-application` (`v2.0.0`) desplegada en Firebase Hosting consumiendo exclusivamente la REST API real.<br>• Aplicación móvil `storepulse-mobile` (`v1.0.1`) compilada para Android con flujos diferenciados para Administrador e Inquilino.<br>• Landing Page `storepulse-landing-page` (`v2.1.0`) actualizada en GitHub Pages con enlaces a producción, sección de video de producto y páginas legales.<br>• Suites de pruebas unitarias, integración y arquitectura ejecutadas en verde en los repositorios implementados. |

### 6.2.2.2. Aspect Leaders and Collaborators

En el Sprint 2 la matriz **LACX** (**L**: Leader, **A**: Accountable, **C**: Collaborator, **X**: Not involved / Informado) refleja la distribución real del equipo sobre los cinco productos implementados y el despliegue productivo:

| Aspecto / Contexto | Araujo Ingunza, Renzo José (`RnArauj0`) | Carranza Tesén, Joaquín Enrique (`thepima`) | Cordova Valdivia, Sebastián (`Sevas04`) | Curi Marcelo, Angelo Marcio (`AngeloC12`) | Diaz Gutierrez, Henry Kevin (`HenryDiaz12`) | Esquivel León, Miguel Juan Diego (`juandyoff`) |
| :--- | :---: | :---: |:---------------------------------------:| :---: |:-------------------------------------------:|:----------------------------------------------:|
| Gestión GitFlow, Releases y Despliegue Cloud | **L** | **A** |                  **C**                  | **C** |                    **C**                    |                     **C**                      |
| REST API (`storepulse-platform`): IAM, Profiles, Property & Assets | **A** | **L** |                  **C**                  | **C** |                    **C**                    |                     **C**                      |
| REST API (`storepulse-platform`): Monitoring, Safety, Dashboard, Billing & Subscriptions | **C** | **C** |                  **C**                  | **L** |                    **L**                    |                     **C**                      |
| Web Application (`storepulse-web-application`): Integración REST API y Vistas Admin | **A** | **L** |                  **X**                  | **C** |                    **C**                    |                     **C**                      |
| Edge API (`storepulse-edge`): Device IAM, Buffering SQLite, Safety & Analytics | **L** | **A** |                  **C**                  | **C** |                    **L**                    |                     **C**                      |
| Mobile Application (`storepulse-mobile`): Arquitectura Flutter, BLoC, Monitoreo y Suscripciones | **A** | **L** |                  **C**                  | **C** |                    **C**                    |                     **C**                      |
| Landing Page (`storepulse-landing-page`): Video, CTAs a Web App, i18n y Legal (`v2.1.0`) | **A** | **C** |                  **C**                  | **C** |                    **C**                    |                     **L**                      |

### 6.2.2.3. Sprint Backlog 2

La siguiente tabla detalla la descomposición en tareas de las historias abordadas durante el **Sprint 2** a lo largo de la REST API, la Web Application, el Edge Gateway, la Mobile Application y la evolución del Landing Page:

| Story Id | Story Title | Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| US-01, US-02, TS-01, TS-02 | Registro, inicio de sesión y autenticación JWT | T2-01 | Implementar IAM Context y filtros JWT en Spring Boot | Desarrollar controladores `/authentication` y `/users/me`, emisión/validación de JWT y reglas `WebSecurityConfiguration`. | 8 | Carranza Tesén, Joaquín Enrique | DONE |
| US-03, US-04, TS-03 | Recuperación de contraseña y cierre de sesión | T2-02 | Implementar flujo de recuperación y sign-out en Backend y Mobile | Exponer `/password-recoveries` y `/reset` con entrega de códigos y pantallas `ForgotPasswordPage` / `ResetPasswordPage` en Flutter. | 6 | Araujo Ingunza, Renzo José | DONE |
| US-05, US-06, US-07, TS-04 | Control de acceso por rol y perfil de usuario | T2-03 | Integrar Profiles Context y aislamiento por rol | Implementar `/users/{userId}/profile` en Platform, store Angular de perfiles y pantallas `ProfilePage` / `SessionViewModel` en Mobile. | 6 | Carranza Tesén, Joaquín Enrique | DONE |
| US-08–US-13, US-57, TS-05–TS-10 | Gestión de galería, locales, áreas comunes e invitaciones | T2-04 | Implementar Property Management Context e invitaciones por token | Construir agregados `CommercialGallery`, `CommercialUnit` y `TenantInvitation`, endpoints REST y layouts compartidos en Web App. | 10 | Carranza Tesén, Joaquín Enrique | DONE |
| US-34, US-35, US-49, TS-23 | Comunicación, notificaciones y asignaciones | T2-05 | Implementar Property Communication Context y pruebas unitarias | Desarrollar `ConversationsController`, `TenantNotificationsController`, `TenantAssignmentsController` y pruebas de dominio/controlador. | 8 | Esquivel León, Miguel Juan Diego | DONE |
| US-14–US-18, TS-11–TS-14, MS-01–MS-03 | Registro, estado y salud técnica de dispositivos IoT | T2-06 | Implementar Resource & Asset Management Context y Device IAM en Edge | Exponer `/resources` e `/iot-devices` en Platform y registro/rotación/revocación de `X-API-Key` en `storepulse-edge`. | 8 | Cordova Valdivia, Sebastián | DONE |
| US-19–US-21, US-28–US-30, US-50–US-53, US-59, TS-15–TS-20, TS-22, TS-30, TS-31 | Monitoreo, reglas de seguridad, alertas y dashboard | T2-07 | Implementar Monitoring, Safety y Dashboard Analytics | Construir ingestión de telemetría, evaluación de reglas, ciclo `acknowledge`/`resolve` de alertas, resumen `/dashboard/summary` y notificación al inquilino. | 10 | Curi Marcelo, Angelo Marcio | DONE |
| US-39–US-42, TS-24–TS-26, MS-07–MS-09 | Continuidad operativa offline y Edge Analytics | T2-08 | Desarrollar buffering SQLite, sincronización y Edge Analytics | Implementar persistencia local en SQLite, reenvío de `supplyVoltage` y `bufferedEvents`, ACL `AnalyticsContextFacade`, endpoints locales y pruebas API. | 10 | Diaz Gutierrez, Henry Kevin | DONE |
| US-31–US-33, US-36–US-38, TS-21 | Facturación verificable y reclamos de servicios | T2-09 | Implementar Utility Billing Context y disputas de facturación | Desarrollar generación, verificación y emisión de facturas (`/utility-bills`) y flujo de reclamos (`/billing-disputes`) junto con su integración Angular. | 8 | Diaz Gutierrez, Henry Kevin | DONE |
| US-44–US-48, TS-27, TS-28 | Suscripciones, planes y pagos de galería | T2-10 | Implementar Subscriptions & Payments en Backend, Web y Mobile | Exponer `/subscription-plans` y `/subscriptions`, checkout/renovación y formateo de planes y cobertura IoT en Flutter (`SubscriptionCheckoutPage`). | 8 | Araujo Ingunza, Renzo José | DONE |
| US-02, US-19, US-50, US-51 | Integración completa Web & Mobile contra Backend Railway | T2-11 | Retirar API simulada y conectar clientes web/móvil a Railway | Actualizar `environment.ts` en Angular, eliminar `json-server`, configurar `ApiConfig.baseUrl` en Flutter y validar flujos en producción. | 8 | Carranza Tesén, Joaquín Enrique | DONE |
| VS-06, VS-08, VS-09, VS-10 | Video de producto, CTAs a Web App, i18n y términos en Landing Page | T2-12 | Actualizar Landing Page (`v2.1.0`) y publicar en GitHub Pages | Incorporar sección de video de producto, enlazar CTAs hacia `storepulse-web-app.web.app`, completar textos EN/ES y ajustar diseño responsive. | 6 | Esquivel León, Miguel Juan Diego | DONE |

Las siguientes capturas de Trello evidencian el avance y cierre de los tableros por épica asociados al **Sprint Backlog 2**:

* **EP-01 — Landing Page (`Hecho: 9`)**

![Tablero Trello EP-01 Landing Page](../../assets/sprints/sprint-2/trello-ep01-landing-page.jpg)

* **EP-02 & EP-03 — Gestión de acceso y cuentas y Gestión de perfil de usuario (`Hecho: 11`)**

![Tablero Trello EP-02 y EP-03 IAM y Perfiles](../../assets/sprints/sprint-2/trello-ep02-ep03-iam-profiles.jpg)

* **EP-04 — Gestión del inmueble y locales (`Hecho: 12`)**

![Tablero Trello EP-04 Propiedad y Locales](../../assets/sprints/sprint-2/trello-ep04-property-management.jpg)

* **EP-05 — Gestión de dispositivos IoT (`Hecho: 12`)**

![Tablero Trello EP-05 Dispositivos IoT](../../assets/sprints/sprint-2/trello-ep05-iot-devices.jpg)

* **EP-06 — Monitoreo de seguridad y emergencias (`Lista de tareas: 3`, `Hecho: 12`)**

![Tablero Trello EP-06 Seguridad y Emergencias](../../assets/sprints/sprint-2/trello-ep06-safety-emergencies.jpg)

### 6.2.2.4. Development Evidence for Sprint Review

Durante el **Sprint 2** el trabajo colaborativo bajo GitFlow se distribuyó en seis repositorios activos dentro de la organización `VanguardTechIot`:

| Repository | URL | Main Branches Used in Sprint 2 |
| :--- | :--- | :--- |
| `storepulse-platform` | https://github.com/VanguardTechIot/storepulse-platform | `main` (`1.0.0`), `develop`, `release/1.0.0`, `feature/*` |
| `storepulse-web-application` | https://github.com/VanguardTechIot/storepulse-web-application | `main` (`2.0.0`), `develop`, `release/2.0.0`, `feature/*` |
| `storepulse-edge` | https://github.com/VanguardTechIot/storepulse-edge | `main` (`1.0.1`), `develop`, `release/1.0.0`, `release/1.0.1`, `feature/*` |
| `storepulse-mobile` | https://github.com/VanguardTechIot/storepulse-mobile | `main` (`1.0.1`), `develop`, `release/1.0.0`, `release/1.0.1`, `feature/*` |
| `storepulse-landing-page` | https://github.com/VanguardTechIot/storepulse-landing-page | `main` (`2.1.0`), `develop`, `release/2.1.0`, `feature/*` |
| `storepulse-report` | https://github.com/VanguardTechIot/storepulse-report | `main` (`v2.1.0`), `develop`, `feature/*` |

La siguiente tabla reúne una muestra representativa de *commits* verificados en los repositorios durante el Sprint 2 (siguiendo Conventional Commits y flujo de ramas GitFlow):

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `storepulse-platform` | `develop` | `db6a35feabacc6e963e635228b9bc7190e5cecff` | `feat(config): enable demo data in application properties` | — | 2026-11-10 |
| `storepulse-platform` | `develop` | `f6469a08f20669120dd3dfe99816deae30be9e17` | `feat(shared): load the demo gallery on the first start` | — | 2026-11-09 |
| `storepulse-platform` | `develop` | `ecbbf9ce6a371742e9dcdd491bc2bb8c362493c1` | `feat(billing): implement billing dispute command service` | — | 2026-11-06 |
| `storepulse-platform` | `develop` | `0e91e8b1770b3ca85bda35a44ef60c409f667e21` | `feat(safety): notify tenant of new alerts` | — | 2026-11-10 |
| `storepulse-platform` | `develop` | `0e8aa64d98c219f8ad9c63c0a1671ff843cccf1e` | `test(assets): cover the activation, connectivity and fault rules of IoT devices` | — | 2026-11-09 |
| `storepulse-platform` | `develop` | `11e0765f67a7ca2e5cb8de56034bb11aa96bbef1` | `test(property-communication): cover conversation and notification rules, tenant assignment and the conversations controller` | — | 2026-11-07 |
| `storepulse-web-application` | `develop` | `be3a1ff118d0bb6cb35946561396290bd1e8114c` | `refactor(environment): update API base URL to reflect deployment on Railway` | — | 2026-11-10 |
| `storepulse-web-application` | `develop` | `6e807a1f39a61b36834d628cae1baa3c29f10c4c` | `feat(iam): sign in and sign up against the authentication api` | — | 2026-11-09 |
| `storepulse-web-application` | `develop` | `4da288b26b92d1439c4d85ce40fee7aa471cc5d1` | `chore: remove the local json api` | — | 2026-11-09 |
| `storepulse-web-application` | `develop` | `c879b0b82cd91a3f8ad134d08629c08c4ff6cd99` | `refactor(monitoring): remove code comments` | — | 2026-11-10 |
| `storepulse-web-application` | `develop` | `2993716570a00d65b0616c79d62149615809b7bd` | `style(property): share the page layout of Property Management and Property Communication and use the theme tokens` | — | 2026-11-07 |
| `storepulse-edge` | `develop` | `d4034ca8b3b8072e0795fb68113bcf974ae06ca0` | `feat(iam): add docstrings for IAM bounded context interfaces and error handlers` | — | 2026-11-12 |
| `storepulse-edge` | `develop` | `7bd57b9cb7cb22af6abfb136af7f60e61b7084ce` | `feat(analytics): add Flask REST blueprint for overview, device stats and notifications` | — | 2026-11-15 |
| `storepulse-edge` | `develop` | `4781948db6a5f781f24612f6afb113e62c8c2479` | `test(analytics): add end-to-end API integration tests for analytics blueprint` | — | 2026-11-15 |
| `storepulse-edge` | `develop` | `3e748af51b76e07248b4bbbc27f6896c097de67c` | `test(analytics): add unit and SQLite persistence tests for domain, services and facade` | — | 2026-11-15 |
| `storepulse-edge` | `develop` | `37178e2cbe3b9a608cb2af7b666d5cb7b60c93b6` | `fix(monitoring): add missing telemetry columns on start` | — | 2026-11-13 |
| `storepulse-edge` | `develop` | `665ccc7cb768f429a154ea6accd949ca9a90dc79` | `feat(monitoring): send the supply voltage and buffered events to the platform` | — | 2026-11-12 |
| `storepulse-mobile` | `develop` | `f41432999970871e515e6075986b9c6d9c17fa5b` | `feat(main): integrate session management with Bloc and update navigation` | — | 2026-11-12 |
| `storepulse-mobile` | `develop` | `24b645e88e970315122d16757ca160b773a90d23` | `docs(readme): describe mobile architecture, setup, features and routes` | — | 2026-11-15 |
| `storepulse-mobile` | `develop` | `7b5237e170e6930b7bbe9e6b269170ae80a980af` | `fix(subscriptions): format English feature keys, plan names, and statuses for UI` | — | 2026-11-14 |
| `storepulse-mobile` | `develop` | `f477ecfdf24964ddff21fe91f83abc43222d8bce` | `feat(main): add monitoring tab` | — | 2026-11-10 |
| `storepulse-mobile` | `develop` | `f5ac41de77069facca57f3f51af5ba85caca3c4f` | `feat(core): use the deployed platform as the default api` | — | 2026-11-13 |
| `storepulse-landing-page` | `develop` | `33596292093030e01a892698cc2731d32ca9ef34` | `feat(i18n): update default language to English and improve language switch functionality` | — | 2026-10-20 |
| `storepulse-landing-page` | `develop` | `f5537ddf0ffc5d743ce7b3ff0c848a66925c137a` | `refactor(landing): replace demo cta, fix footer links, and improve navbar responsiveness` | — | 2026-11-15 |
| `storepulse-landing-page` | `develop` | `6b8d4d974a004d40d0b5b809ba8ebc364a598e37` | `feat(landing): link the get started button to the web app sign up` | — | 2026-11-10 |
| `storepulse-landing-page` | `develop` | `a73823d7e2930b68242bcf66998e032ba4f0fa6b` | `feat(landing): add the product video section and link the watch demo button to it` | — | 2026-11-10 |
| `storepulse-landing-page` | `develop` | `d0c7f31efb43ff922a96aa7cbd6957dad23153a3` | `fix(landing): link navbar login to web app` | — | 2026-10-20 |
| `storepulse-landing-page` | `develop` | `eca8548ff1dd97d8d340dcdff2528dedc0a27bd8` | `refactor(landing): simplify footer and metadata wording` | — | 2026-10-20 |

### 6.2.2.5. Testing Suite Evidence for Sprint Review

A diferencia del Sprint 1, el **Sprint 2** ejecuta suites de pruebas automatizadas sobre los cuatro repositorios de aplicación y servicio:

| Repositorio | Framework de Pruebas | Alcance Verificado | Resultado de Ejecución |
| :--- | :--- | :--- | :--- |
| `storepulse-platform` | JUnit 5, Mockito, Spring Boot MockMvc y ArchUnit (`./mvnw test`) | 32 clases de prueba que cubren reglas de dominio, servicios de aplicación, ACL, controladores REST, arranque del contexto Spring Boot y arquitectura hexagonal/DDD por Bounded Context (`ArchitectureTest`). | **106 pruebas ejecutadas, 0 fallos, 0 errores, 0 omitidas (`BUILD SUCCESS`)** |
| `storepulse-web-application` | Vitest 5 (`ng test --watch=false`) | 24 archivos `.spec.ts` sobre entidades, *value objects*, *stores* con señales, interceptor IAM, manejo de errores API (`toApiError`) y componente raíz `App`. | **24 archivos de prueba, 86 pruebas aprobadas** |
| `storepulse-edge` | `unittest` de Python + cliente Flask de pruebas + SQLite temporal | Pruebas de dominio puro (`TelemetryAnalyticsService`), persistencia/servicios/fachada ACL en SQLite y flujo HTTP de extremo a extremo IAM → Monitoring → Safety → Analytics. | **6 pruebas ejecutadas, OK (0 fallos)** |
| `storepulse-mobile` | `flutter_test` | Pruebas unitarias de dominio (`iam`, `profiles_preferences`), aislamiento de consultas por rol en `SubscriptionViewModel` (`TENANT` vs `GALLERY_ADMINISTRATOR`) y pruebas de widgets (`IamHeader`, `StorePulseApp`). | **13 pruebas aprobadas (4 archivos `.dart`)** |

La siguiente tabla resume los casos de prueba representativos verificados por producto y Bounded Context durante el Sprint 2:

| Test Id | Tipo | Archivo | Related Story | Escenario de aceptación / Verificación | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TS2-01 | Arquitectura / DDD | `storepulse-platform/.../ArchitectureTest.java` | TS-01 – TS-28 | Verifica aislamiento del dominio y comunicación exclusiva entre Bounded Contexts vía fachadas `interfaces.acl` (4 reglas ArchUnit). | PASSED |
| TS2-02 | Unitaria (Dominio) | `storepulse-platform/.../assets/.../IoTDeviceTest.java` | US-15, US-16, US-17, US-18 | Valida componentes por tipo de nodo, activación/desactivación, fallas de voltaje fuera de 4.5–5.5 V y pérdida de conectividad (11 casos). | PASSED |
| TS2-03 | Integración REST | `storepulse-platform/.../monitoring/.../TelemetryControllerTest.java` | TS-15, TS-19 | Comprueba recepción y consulta de telemetría HTTP en `/api/v1/telemetry` con validación de visibilidad por usuario. | PASSED |
| TS2-04 | Unitaria (Dominio) | `storepulse-platform/.../safety/.../AlertTest.java` | US-20, US-21, US-53, TS-16 | Valida transiciones de estado de alerta (`ACTIVE` → `ACKNOWLEDGED` → `RESOLVED`) y generación ante mediciones fuera de umbral. | PASSED |
| TS2-05 | Integración REST | `storepulse-platform/.../dashboardanalytics/.../DashboardControllerTest.java` | US-50, TS-31 | Verifica el endpoint `/api/v1/dashboard/summary` consolidando métricas de alertas activas y consumo mensual. | PASSED |
| TS2-06 | Integración REST | `storepulse-platform/.../propertycommunication/.../ConversationsControllerTest.java` | US-34, US-35, TS-23 | Valida creación de conversaciones, envío de mensajes con adjuntos y resolución por parte del administrador. | PASSED |
| TS2-07 | Integración REST | `storepulse-platform/.../subscriptionspayments/.../SubscriptionsControllerTest.java` | US-44, US-46, US-47 | Comprueba contratación de suscripción, cancelación/reactivación de renovación y consulta de historial de pagos. | PASSED |
| TS2-08 | Integración REST | `storepulse-platform/.../utilitybilling/.../UtilityBillsControllerTest.java` y `BillingDisputesControllerTest.java` | US-32, US-37, US-38, TS-21 | Valida ciclo de factura (`DRAFT` → `VERIFIED` → `ISSUED`) y apertura/revisión/resolución de reclamos. | PASSED |
| TS2-09 | Unitaria (Frontend) | `storepulse-web-application/.../commercial-unit.entity.spec.ts` y `tenant-invitation.entity.spec.ts` | US-09, US-11, US-12 | Valida reglas de unidades comerciales, códigos únicos, baja condicionada y expiración/revocación de invitaciones (10 casos). | PASSED |
| TS2-10 | Unitaria (Frontend) | `storepulse-web-application/.../utility-bill.entity.spec.ts` y `utility-billing.store.spec.ts` | US-30, US-32, TS-22 | Comprueba detección de desvíos > 20 % respecto a línea base histórica y flujo del store de facturación (9 casos). | PASSED |
| TS2-11 | Unitaria / HTTP (Frontend) | `storepulse-web-application/.../iam.interceptor.spec.ts` | US-02, US-05, TS-01 | Verifica inyección automática de `Authorization: Bearer <token>` y cierre de sesión ante respuestas HTTP `401`. | PASSED |
| TS2-12 | Integración End-to-End (Edge) | `storepulse-edge/test/test_analytics_api.py` | TS-25, TS-26, MS-02, MS-07 | Simula flujo completo: registro de dispositivo (`201`), ingesta de telemetría con caída de backend (`202` en cola), cálculo de batería baja (`3.1 V`) y notificación local en `/api/v1/analytics/notifications`. | PASSED |
| TS2-13 | Unitaria / SQLite (Edge) | `storepulse-edge/test/test_analytics_domain_and_application.py` | TS-22, US-41, MS-09 | Verifica clasificación de alimentación (red eléctrica vs batería 18650), detección de anomalías tras línea base y consolidación de alertas en ventana de 5 minutos (5 casos). | PASSED |
| TS2-14 | Unitaria / Widget (Mobile) | `storepulse-mobile/test/iam_profiles_domain_test.dart`, `subscription_view_model_test.dart`, `iam_header_test.dart`, `widget_test.dart` | US-01–US-07, US-45 | Valida reglas IAM/Profiles, separación de vistas por rol (`TENANT` sin llamadas exclusivas de administrador) y renderizado inicial de `StorePulseApp` (13 casos). | PASSED |

#### 6.2.2.6. Execution Evidence for Sprint Review

Durante la Sprint Review del **Sprint 2** se demostró el funcionamiento integrado de toda la solución:

1. **REST API (`storepulse-platform`)**: Arranque en producción en Railway conectado a MySQL con carga inicial de datos demostrativos, emisión de tokens JWT, gestión de galería/unidades, recepción de telemetría desde el Edge, escalamiento automático de alertas y emisión de recibos/suscripciones.
2. **Edge Gateway (`storepulse-edge`)**: Recepción autenticada (`X-API-Key`) de paquetes enviados por nodos ESP32, evaluación local inmediata de reglas de seguridad, almacenamiento en buffer SQLite ante ausencia de red y sincronización periódica hacia la nube junto con exposición del resumen analítico local.
3. **Web Application (`storepulse-web-application`)**: Flujo completo del **Administrador de Galería** desde la interfaz Angular conectada a Railway: autenticación, panel consolidado (`Dashboard`), gestión de locales/áreas comunes e invitaciones por enlace, monitoreo de dispositivos IoT, centro de alertas, facturación con desglose, reclamos, conversaciones y suscripciones.
4. **Mobile Application (`storepulse-mobile`)**: Flujo multirol en Android (**Administrador** e **Inquilino**) con inicio/cierre de sesión persistido, dashboard de seguridad y consumo en tiempo real, monitoreo de sensores por local, visualización de cobertura/suscripción y gestión de perfil.
5. **Landing Page (`storepulse-landing-page` `v2.1.0`)**: Visualización del video de presentación del producto, navegación directa a registro/inicio de sesión en la aplicación web desplegada, cambio de idioma EN/ES y páginas legales.

**Evidencia de ejecución — Backend (`storepulse-platform`, Swagger UI en Railway)**

![Ejecución de StorePulse REST API en Swagger UI](../../assets/sprints/sprint-2/execution-backend-swagger.png)

**Evidencia de ejecución — Edge Gateway (`storepulse-edge`, terminal LAN integrada con Railway)**

![Ejecución de StorePulse Edge Gateway](../../assets/evidence_deployment/20-storepulse-edge-execution.jpeg)

**Evidencia de ejecución — Web Application (`storepulse-web-application`, Dashboard consolidado)**

![Ejecución del Dashboard Web de StorePulse](../../assets/sprints/sprint-2/execution-web-dashboard.png)

**Evidencia de ejecución — Mobile Application (`storepulse-mobile`, Dashboard Local del Inquilino)**

![Ejecución de StorePulse Mobile para Inquilino](../../assets/sprints/sprint-2/execution-mobile-dashboard.jpg)

**Evidencia de ejecución — Landing Page (`storepulse-landing-page` v2.1.0, Video y acceso a Web App)**

![Ejecución del Landing Page v2.1.0 con video de producto](../../assets/sprints/sprint-2/execution-landing-page.jpg)

#### 6.2.2.7. Services Documentation Evidence for Sprint Review

En esta sección del informe se presentan los principales endpoints desarrollados en el backend del proyecto (`storepulse-platform`) y en la pasarela local (`storepulse-edge`), detallando las funcionalidades implementadas durante el Sprint 2.

**Backend Desplegado**

[Ver Swagger API Documentation](https://storepulse-platform-production.up.railway.app/swagger-ui.html)

## Authentication & Users Services (`storepulse-platform`)

| Método | Endpoint | Función |
|---|---|---|
| POST | **/api/v1/authentication/sign-up** | Permite registrar nuevos usuarios en la plataforma (`GALLERY_ADMINISTRATOR` / `TENANT`). |
| POST | **/api/v1/authentication/sign-in** | Permite iniciar sesión y generar el token JWT de autenticación. |
| POST | **/api/v1/authentication/sign-out** | Cierra la sesión activa del usuario autenticado. |
| POST | **/api/v1/password-recoveries** | Solicita el código temporal de recuperación de contraseña por correo electrónico. |
| POST | **/api/v1/password-recoveries/reset** | Restablece la contraseña validando el código temporal recibido. |
| GET | **/api/v1/users/me** | Obtiene los datos de la cuenta del usuario autenticado actual. |

---

## Profiles & Preferences Services (`storepulse-platform`)

| Método | Endpoint | Función |
|---|---|---|
| GET | **/api/v1/users/{userId}/profile** | Obtiene la información del perfil asociada al usuario indicado. |
| PUT | **/api/v1/users/{userId}/profile** | Permite actualizar los datos personales, contacto y foto del perfil del usuario. |

---

## Property Management Services (`storepulse-platform`)

| Método | Endpoint | Función |
|---|---|---|
| GET | **/api/v1/galleries** | Lista las galerías comerciales del administrador consultado (`administratorId`). |
| GET | **/api/v1/galleries/{galleryId}** | Obtiene la información detallada de una galería comercial mediante su Id. |
| POST | **/api/v1/galleries** | Registra una nueva galería comercial para el administrador autenticado. |
| PUT | **/api/v1/galleries/{galleryId}** | Actualiza el nombre, dirección y total de locales de la galería. |
| GET | **/api/v1/galleries/{galleryId}/units** | Lista los locales (`STORE`) y áreas comunes (`COMMON_AREA`) registrados en una galería. |
| POST | **/api/v1/galleries/{galleryId}/units** | Registra un nuevo local o área común dentro de la galería. |
| GET | **/api/v1/units/{unitId}** | Obtiene la información detallada de un local o área común mediante su Id. |
| PATCH | **/api/v1/units/{unitId}** | Actualiza datos, estado operativo (`AVAILABLE`, `OCCUPIED`, `MAINTENANCE`) o baja lógica de la unidad. |
| POST | **/api/v1/units/{unitId}/invite** | Envía una invitación de vinculación por correo al inquilino de un local disponible. |
| GET | **/api/v1/tenant-invitations** | Lista las invitaciones emitidas en la galería (`galleryId`), de la más reciente a la más antigua. |
| GET | **/api/v1/tenant-invitations/by-token/{token}** | Consulta el detalle de una invitación pendiente a partir de su token de enlace. |
| POST | **/api/v1/tenant-invitations/accept** | Permite al inquilino autenticado aceptar una invitación usando su token de enlace. |
| PATCH | **/api/v1/tenant-invitations/{invitationId}/revoke** | Revoca una invitación pendiente emitida por la administración de la galería. |

---

## Property Communication Services (`storepulse-platform`)

| Método | Endpoint | Función |
|---|---|---|
| GET | **/api/v1/conversations** | Obtiene las conversaciones del usuario autenticado, ordenadas de la más reciente a la más antigua. |
| GET | **/api/v1/conversations/{conversationId}** | Obtiene el detalle de una conversación específica del usuario autenticado. |
| POST | **/api/v1/conversations** | Inicia una nueva conversación asociada a un local activo del inquilino. |
| PATCH | **/api/v1/conversations/{conversationId}/resolve** | Marca una conversación del administrador como resuelta. |
| GET | **/api/v1/conversations/{conversationId}/messages** | Lista los mensajes de una conversación del usuario autenticado. |
| POST | **/api/v1/conversations/{conversationId}/messages** | Envía un nuevo mensaje con archivos adjuntos opcionales dentro de la conversación. |
| GET | **/api/v1/tenant-notifications** | Obtiene las notificaciones enviadas por el administrador o recibidas por el inquilino. |
| POST | **/api/v1/tenant-notifications** | Envía una notificación directa a un inquilino de la galería. |
| POST | **/api/v1/tenant-notifications/announcements** | Publica un comunicado o aviso de incidente a los inquilinos de los locales seleccionados. |
| PATCH | **/api/v1/tenant-notifications/{notificationId}/retry** | Reintenta el envío de una notificación fallida. |
| PATCH | **/api/v1/tenant-notifications/{notificationId}/read** | Marca una notificación recibida por el inquilino como leída. |
| GET | **/api/v1/communication-logs** | Lista los registros de trazabilidad de comunicaciones del administrador. |
| POST | **/api/v1/communication-logs** | Registra una nueva entrada en el historial de comunicaciones. |
| GET | **/api/v1/tenant-assignments** | Lista las asignaciones activas o históricas de inquilinos visibles para el usuario. |
| POST | **/api/v1/tenant-assignments** | Asigna directamente un inquilino registrado a un local disponible de la galería. |
| PATCH | **/api/v1/tenant-assignments/{assignmentId}/terminate** | Finaliza una asignación activa y libera el local correspondiente. |

---

## Resource & Asset Management Services (`storepulse-platform`)

| Método | Endpoint | Función |
|---|---|---|
| GET | **/api/v1/resources** | Obtiene el catálogo de recursos monitoreados (stands y áreas comunes) vinculables a unidades de la galería. |
| GET | **/api/v1/iot-devices** | Lista los dispositivos IoT instalados en los recursos de la galería del administrador. |
| GET | **/api/v1/iot-devices/{iotDeviceId}** | Obtiene el detalle de un dispositivo IoT específico mediante su Id. |
| POST | **/api/v1/iot-devices** | Registra e instala un dispositivo IoT asociado a un recurso de la galería. |
| PATCH | **/api/v1/iot-devices/{iotDeviceId}/deactivation** | Desactiva temporalmente la recepción de datos de un dispositivo (p. ej. mantenimiento). |
| PATCH | **/api/v1/iot-devices/{iotDeviceId}/reactivation** | Reactiva un dispositivo previamente desactivado para reanudar su monitoreo. |

---

## Service Execution & Monitoring Services (`storepulse-platform`)

| Método | Endpoint | Función |
|---|---|---|
| POST | **/api/v1/telemetry** | Registra paquetes de telemetría enviados por los dispositivos a través del Edge Gateway. |
| GET | **/api/v1/telemetry** | Consulta la telemetría de los dispositivos visibles para el usuario (`deviceId` opcional). |
| GET | **/api/v1/telemetry/{telemetryId}** | Obtiene el detalle de un registro de telemetría por su Id. |
| GET | **/api/v1/monitored-resources** | Lista los recursos monitoreados visibles para el usuario junto con sus dispositivos asociados. |
| GET | **/api/v1/sensors/status** | Obtiene la última lectura de cada sensor de un dispositivo o recurso (`deviceId` / `resourceId`). |
| GET | **/api/v1/consumption** | Obtiene el consumo acumulado por periodo de los recursos visibles (`resourceId` opcional). |

---

## Safety & Emergencies Services (`storepulse-platform`)

| Método | Endpoint | Función |
|---|---|---|
| GET | **/api/v1/alerts** | Lista las alertas generadas por los dispositivos visibles para el usuario, ordenadas por recencia. |
| GET | **/api/v1/alerts/{alertId}** | Obtiene el detalle de una alerta específica mediante su Id. |
| PATCH | **/api/v1/alerts/{alertId}/acknowledge** | Confirma que una alerta activa de la galería está siendo atendida. |
| PATCH | **/api/v1/alerts/{alertId}/resolve** | Resuelve una alerta confirmada registrando el resultado de la atención. |
| GET | **/api/v1/device-states** | Consulta el estado operativo/seguridad actual de un dispositivo visible (`deviceId`). |
| GET | **/api/v1/safety-rules** | Obtiene el catálogo completo de reglas de seguridad por tipo de sensor. |
| GET | **/api/v1/safety-rules/{safetyRuleId}** | Obtiene el detalle de una regla de seguridad específica por su Id. |

---

## Dashboard & Analytics Services (`storepulse-platform`)

| Método | Endpoint | Función |
|---|---|---|
| GET | **/api/v1/dashboard/summary** | Obtiene el resumen consolidado de alertas activas y consumo de energía y agua del mes actual. |

---

## Utility Billing & Disputes Services (`storepulse-platform`)

| Método | Endpoint | Función |
|---|---|---|
| GET | **/api/v1/utility-bills** | Lista los recibos de servicios visibles para el usuario (`unitId` opcional), del más reciente al más antiguo. |
| GET | **/api/v1/utility-bills/{utilityBillId}** | Obtiene el detalle y desglose verificable de un recibo mediante su Id. |
| POST | **/api/v1/utility-bills** | Genera un recibo en borrador (`DRAFT`) para un local comercial y periodo mensual determinado. |
| PATCH | **/api/v1/utility-bills/{utilityBillId}/verify-data** | Verifica las mediciones base de un recibo antes de su emisión. |
| PATCH | **/api/v1/utility-bills/{utilityBillId}/issue** | Emite formalmente un recibo verificado fijando su fecha de vencimiento y notificando al inquilino. |
| GET | **/api/v1/billing-disputes** | Lista los reclamos sobre recibos visibles para el usuario (`utilityBillId` opcional). |
| GET | **/api/v1/billing-disputes/{billingDisputeId}** | Obtiene el detalle de un reclamo de facturación mediante su Id. |
| POST | **/api/v1/billing-disputes** | Permite al inquilino autenticado registrar un reclamo sobre un recibo emitido. |
| PATCH | **/api/v1/billing-disputes/{billingDisputeId}/review** | Cambia el estado de un reclamo abierto a revisión por parte de la administración. |
| PATCH | **/api/v1/billing-disputes/{billingDisputeId}/resolve** | Resuelve un reclamo de facturación registrando la decisión administrativa. |

---

## Subscriptions & Payments Services (`storepulse-platform`)

| Método | Endpoint | Función |
|---|---|---|
| GET | **/api/v1/subscription-plans** | Obtiene el catálogo de planes de suscripción publicados en StorePulse. |
| GET | **/api/v1/subscriptions** | Obtiene la suscripción vigente de la galería consultada (`galleryId`). |
| POST | **/api/v1/subscriptions** | Contrata o actualiza el plan de suscripción de la galería procesando el pago asociado. |
| POST | **/api/v1/subscriptions/{subscriptionId}/cancel-renewal** | Cancela la renovación automática de la suscripción. |
| POST | **/api/v1/subscriptions/{subscriptionId}/reactivate-renewal** | Reactiva la renovación automática de la suscripción. |
| GET | **/api/v1/subscriptions/{subscriptionId}/payments** | Obtiene el historial de pagos asociados a una suscripción, del más reciente al más antiguo. |

---

## Edge Gateway Services (`storepulse-edge` — Gateway Local LAN)

El servicio Edge se ejecuta en la red local de la galería comercial (`http://0.0.0.0:5000/api/v1`) sobre Flask 3.1 y SQLite para garantizar operación continua y sincronización hacia la nube:

| Método | Endpoint | Función |
|---|---|---|
| POST | **/api/v1/iam/authentications** | Autentica un nodo ESP32 al iniciar mediante `device_id` y cabecera `X-API-Key`. |
| GET | **/api/v1/iam/devices** | Lista los dispositivos registrados en el Edge Gateway (requiere JWT de administrador). |
| POST | **/api/v1/iam/devices** | Registra un nodo IoT vinculado a `platform_device_id` y emite su `api_key`. |
| POST | **/api/v1/iam/devices/&lt;device_id&gt;/api-keys** | Rota la `api_key` de un dispositivo activo invalidando la clave anterior. |
| POST | **/api/v1/iam/devices/&lt;device_id&gt;/revocation** | Revoca permanentemente el acceso de un dispositivo en la pasarela local. |
| POST | **/api/v1/monitoring/telemetry** | Recibe mediciones, `supplyVoltage` y `bufferedEvents` (`X-API-Key`), evalúa reglas locales y sincroniza o encola (`201` / `202`). |
| GET | **/api/v1/monitoring/synchronization** | Devuelve el conteo de paquetes locales pendientes de sincronización con `storepulse-platform`. |
| GET | **/api/v1/safety/rules** | Lista las reglas de seguridad activas evaluadas localmente en el Edge Gateway. |
| GET | **/api/v1/analytics/overview** | Expone totales locales de telemetría, alertas activas/críticas y estado de batería de respaldo por galería. |
| GET | **/api/v1/analytics/devices/&lt;platform_device_id&gt;** | Devuelve agregaciones de sensores, estado de salud del nodo y alertas locales de un dispositivo. |
| GET | **/api/v1/analytics/notifications** | Lista las notificaciones locales consolidadas del Edge (filtrables por `status`, `category` y `platformDeviceId`). |
| POST | **/api/v1/analytics/notifications/&lt;notification_id&gt;/acknowledge** | Confirma la atención de una notificación local activa generada en el Edge Gateway. |

#### 6.2.2.8. Software Deployment Evidence for Sprint Review

Al cierre del **Sprint 2**, las aplicaciones y servicios de **StorePulse** se encuentran desplegados y accesibles según su entorno de ejecución:

| Producto | Plataforma / Entorno | Versión / Tag | Enlace de Despliegue / Artefacto |
| :--- | :--- | :--- | :--- |
| **StorePulse Platform (REST API)** | Railway (`storepulse-platform-production`) + Swagger UI | `1.0.0` | https://storepulse-platform-production.up.railway.app/api/v1 <br> Swagger: https://storepulse-platform-production.up.railway.app/swagger-ui.html |
| **StorePulse Web Application** | Firebase Hosting (`storepulse-web-app`) | `2.0.0` | https://storepulse-web-app.web.app (y https://storepulse-web-app.firebaseapp.com) |
| **StorePulse Landing Page** | GitHub Pages | `2.1.0` | https://vanguardtechiot.github.io/storepulse-landing-page/ |
| **StorePulse Mobile (Android)** | Firebase App Distribution (`storepulse-mobile`) | `1.0.0 (2)` | Distribución por invitación a los verificadores del equipo (APK Android) |
| **StorePulse Edge Gateway** | Entorno Local LAN en Gateway (`python main.py` + `storepulse_edge.db`) | `1.0.1` | https://github.com/VanguardTechIot/storepulse-edge/releases/tag/1.0.1 (`http://0.0.0.0:5000/api/v1`) |

##### Despliegue del backend (REST API) en Railway

El backend `storepulse-platform` se desplegó en Railway dentro del proyecto `enthusiastic-reprieve`, en el entorno `production`. Railway construye y publica el servicio automáticamente desde el repositorio de GitHub cada vez que se integra un cambio en la rama configurada, y lo conecta a una base de datos MySQL administrada en el mismo proyecto.

La siguiente figura muestra la vista general del proyecto en Railway, con el servicio `storepulse-platform` y la base de datos `MySQL` (con su volumen persistente `mysql-volume`) en estado `Online`.

![Figura 8. Servicios del proyecto StorePulse en Railway](../../assets/evidence_deployment/08-railway-project-services.jpeg)

La siguiente figura presenta el historial de despliegues del servicio. El despliegue activo, originado desde GitHub, figura como `Deployment successful` y expone el dominio público `storepulse-platform-production.up.railway.app` sobre Java 21 en la región US East.

![Figura 9. Historial de despliegues de storepulse-platform en Railway](../../assets/evidence_deployment/09-railway-platform-deployments.jpeg)

La siguiente figura corresponde a las estadísticas de la base de datos MySQL 8.4 en producción, donde se observan el tiempo de actividad, las conexiones abiertas y las consultas de lectura y escritura generadas por la aplicación.

![Figura 10. Estadísticas de la base de datos MySQL en Railway](../../assets/evidence_deployment/10-railway-mysql-database-stats.jpeg)

La siguiente figura muestra los registros de despliegue del servicio activo. En ellos se confirma que Tomcat inició en el puerto `8080`, que `StorepulseRestApiApplication` arrancó correctamente y que la documentación OpenAPI se inicializó al recibir solicitudes.

![Figura 11. Registros de despliegue de storepulse-platform en Railway](../../assets/evidence_deployment/11-railway-platform-deploy-logs.jpeg)

La siguiente figura presenta la documentación Swagger UI publicada en `https://storepulse-platform-production.up.railway.app/swagger-ui.html`, con la versión `1.0.0` de StorePulse REST API y sus endpoints agrupados por bounded context.

![Figura 12. Swagger UI de StorePulse REST API en producción](../../assets/evidence_deployment/12-swagger-rest-api-production.jpeg)

##### Despliegue de la Web Application en Firebase Hosting

La Web Application se publicó nuevamente en Firebase Hosting, en el proyecto `storepulse-web-app`, ya integrada con la REST API desplegada en Railway. La siguiente figura muestra la descripción general del proyecto en Firebase, con la última implementación de Hosting registrada el 10 de noviembre de 2026.

![Figura 13. Descripción general del proyecto storepulse-web-app en Firebase](../../assets/evidence_deployment/13-firebase-project-overview.jpeg)

La siguiente figura presenta el panel de administración del sitio, con la versión actual publicada y las versiones anteriores, así como los dominios predeterminados `storepulse-web-app.web.app` y `storepulse-web-app.firebaseapp.com`.

![Figura 14. Versiones y dominios del sitio en Firebase Hosting](../../assets/evidence_deployment/14-firebase-hosting-site-versions.jpeg)

A diferencia del Sprint 1, la siguiente figura ya registra consumo del sitio: 1.12 MB de almacenamiento y 6.64 MB de descargas en el periodo de facturación, lo que evidencia accesos reales a la aplicación publicada.

![Figura 15. Métricas de uso de Firebase Hosting en el Sprint 2](../../assets/evidence_deployment/15-firebase-hosting-usage-sprint-2.jpeg)

La siguiente figura muestra la pantalla de inicio de sesión de la Web Application cargada desde `https://storepulse-web-app.web.app/iam/sign-in`, punto de entrada del administrador de galería en producción.

![Figura 16. Web Application de StorePulse en producción](../../assets/evidence_deployment/16-storepulse-web-app-production.jpeg)

##### Despliegue del Landing Page en GitHub Pages

El Landing Page se mantiene publicado en GitHub Pages desde la rama `main` del repositorio `storepulse-landing-page`. La siguiente figura muestra el historial de despliegues del entorno `github-pages`, donde el despliegue activo corresponde a la integración de `release/2.1.0` en `main`.

![Figura 17. Historial de despliegues del Landing Page en GitHub Pages](../../assets/evidence_deployment/17-github-pages-landing-deployments.jpeg)

La siguiente figura presenta el Landing Page cargado en `https://vanguardtechiot.github.io/storepulse-landing-page/`, con la navegación principal, el selector de idioma y los botones de acceso hacia la Web Application.

![Figura 18. Landing Page de StorePulse publicado en GitHub Pages](../../assets/evidence_deployment/18-storepulse-landing-page-production.jpeg)

##### Distribución de la Mobile Application

La aplicación móvil para Android se distribuyó a los verificadores del equipo mediante Firebase App Distribution, en el proyecto `storepulse-mobile`. La siguiente figura muestra la versión `1.0.0 (2)`, publicada el 15 de noviembre de 2026 con la nota *Release 1.0.0: UI refinements and StorePulse branding*, junto con el número de verificadores invitados, aceptados y descargas registradas.

![Figura 19. Distribución de StorePulse Mobile en Firebase App Distribution](../../assets/evidence_deployment/19-firebase-app-distribution-mobile.jpeg)

##### Ejecución del Edge Gateway

El servicio `storepulse-edge` se ejecuta en la red local de la galería con `python main.py`, escuchando en `http://0.0.0.0:5000`, y guarda su información en la base de datos local `storepulse_edge.db`. La siguiente figura evidencia su interacción con la plataforma desplegada:

1. El administrador de galería inicia sesión en la REST API de Railway (`/api/v1/authentication/sign-in`) y obtiene su token de acceso.
2. Con ese token, el Edge registra el nodo `demo-node-01` de tipo `SMOKE_NODE` (`POST /api/v1/iam/devices`) y emite su API key. El Edge verifica el token localmente con la misma clave de firma de la REST API, por lo que el registro no depende de la conexión a internet.
3. El nodo se autentica con su `device_id` y la cabecera `X-API-Key` (`POST /api/v1/iam/authentications`) y el Edge responde `authenticated: True`.
4. El nodo envía una lectura de humo de 350 (`POST /api/v1/monitoring/telemetry`). El Edge la evalúa con sus reglas locales, responde `ALERT` con la acción `SEND_ALERT` y deja el paquete almacenado para su sincronización con la plataforma.

Por seguridad, en la captura se ocultaron la contraseña de la cuenta y la API key emitida para el nodo.

![Figura 20. Ejecución del Edge Gateway integrado con la REST API en Railway](../../assets/evidence_deployment/20-storepulse-edge-execution.jpeg)

#### 6.2.2.9. Team Collaboration Insights during Sprint.

En el **Sprint 2** la colaboración del equipo se amplió del enfoque inicial en el Landing Page y el informe hacia el desarrollo paralelo en los **seis repositorios activos** (`storepulse-platform`, `storepulse-web-application`, `storepulse-edge`, `storepulse-mobile`, `storepulse-landing-page` y `storepulse-report`). Cada integrante trabajó en ramas `feature/*` y el equipo las integró en `develop` y publicó las versiones en `main` mediante ramas `release/*`, siguiendo GitFlow.

Las evidencias corresponden a la sección **Insights > Pulse** de GitHub para el periodo del 15 de octubre al 15 de noviembre de 2026. Las cifras de commits excluyen los merges:

| Repositorio | Autores | Commits | Releases publicados |
| :--- | :---: | :---: | :--- |
| `storepulse-platform` | 6 | 409 | `1.0.0` |
| `storepulse-web-application` | 4 | 171 | `2.0.0` |
| `storepulse-mobile` | 5 | 123 | `1.0.0`, `1.0.1` |
| `storepulse-edge` | 5 | 55 | `1.0.0`, `1.0.1` |
| `storepulse-landing-page` | 6 | 44 | `2.1.0` |

En conjunto, el equipo registró **802 commits** en los cinco repositorios de producto durante el sprint. El mayor volumen se concentró en `storepulse-platform`, donde participaron los seis integrantes, porque la REST API es la base que integran la Web Application, la Mobile Application y el Edge.

La siguiente figura muestra la actividad de `storepulse-platform`: seis autores con 409 commits y la publicación del release `1.0.0`, versión desplegada en Railway.

![Figura 21. GitHub Pulse del repositorio storepulse-platform](../../assets/team/insights/pulse-insights-storepulse-platform-av2.png)

La siguiente figura corresponde a `storepulse-web-application`: cuatro autores con 171 commits y el release `2.0.0`. En `main` se modificaron 546 archivos (13,201 adiciones y 14,696 eliminaciones), producto de la migración de los datos de prueba a la REST API desplegada.

![Figura 22. GitHub Pulse del repositorio storepulse-web-application](../../assets/team/insights/pulse-insights-storepulse-web-application-av2.png)

La siguiente figura presenta la actividad de `storepulse-mobile`: cinco autores con 123 commits y los releases `1.0.0` y `1.0.1` de la aplicación para Android.

![Figura 23. GitHub Pulse del repositorio storepulse-mobile](../../assets/team/insights/pulse-insights-storepulse-mobile-av2.png)

La siguiente figura muestra `storepulse-edge`: cinco autores con 55 commits y los releases `1.0.0` y `1.0.1` del Edge Gateway.

![Figura 24. GitHub Pulse del repositorio storepulse-edge](../../assets/team/insights/pulse-insights-storepulse-edge-av2.png)

La siguiente figura corresponde a `storepulse-landing-page`: seis autores con 44 commits, 22 archivos modificados en `main` (1,207 adiciones y 239 eliminaciones) y el release `2.1.0` publicado en GitHub Pages.

![Figura 25. GitHub Pulse del repositorio storepulse-landing-page](../../assets/team/insights/pulse-insights-storepulse-landing-page-av2.png)

La siguiente figura muestra la actividad de `storepulse-report` durante la semana de cierre del Sprint 2 (8 al 15 de noviembre de 2026): seis autores con 46 commits excluyendo merges, 142 archivos modificados en `main` (2,084 adiciones y 3,152 eliminaciones) y la publicación del release `3.0.0`.

![Figura 26. GitHub Pulse del repositorio storepulse-report](../../assets/team/insights/pulse-insights-storepulse-report-av2.png)

## 6.2.3. Sprint 3

### 6.2.3.1. Sprint Planning 3

| Aspecto | Detalle |
| :--- | :--- |
| **Sprint** | Sprint 3 |
| **Período** | 16/11/2026 – 30/11/2026 |
| **Objetivo del Sprint (Sprint Goal)** | Completar el recorrido IoT de extremo a extremo de **StorePulse**: construir los cuatro nodos ESP32 de la **Embedded Application** (humo, intrusión, consumo y área común) con PlatformIO y simulaciones Wokwi, conectar cualquier nodo nuevo sin registro manual (clave propia del Edge, clave común de los nodos y registro de los nodos detectados desde la Web Application), cobrar los planes con **Stripe Checkout**, avisar por correo al Gallery Administrator de las alertas de emergencia y llevar las alertas y notificaciones a la **Mobile Application**. |
| **Historias y Tareas Planificadas** | • **Nodos IoT (Embedded):** `MS-01`, `MS-02`, `MS-04`, `MS-05`, `MS-06`, `TS-18` <br> • **Conexión de nodos nuevos (Edge, REST API y Web):** `US-14`, `TS-11`, `TS-15`, `TS-19`, `TS-26` <br> • **Alertas de emergencia y notificaciones:** `US-21`, `US-59`, `US-23`, `US-24`, `US-26`, `US-27`, `US-34`, `US-49`, `TS-17`, `TS-30`, `TS-33` <br> • **Suscripciones y Pagos:** `US-44`, `TS-27` |
| **Entregables Esperados** | • REST API `storepulse-platform` (`2.1.0`) desplegada en Railway.<br>• Edge API `storepulse-edge` (`2.0.0`) con la clave del Edge, la clave común de los nodos y el reporte de nodos nuevos.<br>• Web Application `storepulse-web-application` (`3.1.0`) desplegada en Firebase Hosting con los nodos pendientes y el pago con Stripe Checkout.<br>• Mobile Application `storepulse-mobile` (`2.0.1`) distribuida con Firebase App Distribution, con alertas, notificaciones y pago con Stripe Checkout.<br>• Embedded Application `storepulse-embdded-app` (`2.0.1`) con los cuatro nodos ESP32 y sus simulaciones Wokwi.<br>• Suites de pruebas ejecutadas en verde en los repositorios de aplicación y servicio. |

### 6.2.3.2. Aspect Leaders and Collaborators

En el Sprint 3 la matriz **LACX** (**L**: Leader, **A**: Accountable, **C**: Collaborator, **X**: Not involved / Informado) refleja la distribución del equipo, con la Embedded Application como el producto en el que participaron los seis integrantes:

| Aspecto / Contexto | Araujo Ingunza, Renzo José (`RnArauj0`) | Carranza Tesén, Joaquín Enrique (`thepima`) | Cordova Valdivia, Sebastián (`Sevas04`) | Curi Marcelo, Angelo Marcio (`AngeloC12`) | Diaz Gutierrez, Henry Kevin (`HenryDiaz12`) | Esquivel León, Miguel Juan Diego (`juandyoff`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Gestión GitFlow, Releases, Despliegue e Informe | **C** | **L** | **C** | **C** | **C** | **C** |
| Embedded: nodo de humo (`smoke-node`) | **X** | **C** | **X** | **L** | **X** | **X** |
| Embedded: nodo de intrusión (`intrusion-node`) y su simulación Wokwi | **X** | **C** | **X** | **X** | **L** | **L** |
| Embedded: nodo de consumo (`consumption-node`) | **L** | **L** | **X** | **X** | **X** | **X** |
| Embedded: nodo de área común (`common-area-node`) | **X** | **C** | **L** | **X** | **X** | **X** |
| Conexión de nodos nuevos: clave del Edge, nodos detectados (REST API, Edge, Web, Embedded) | **C** | **L** | **X** | **C** | **X** | **X** |
| Edge API: documentación OpenAPI | **L** | **A** | **X** | **X** | **X** | **X** |
| Suscripciones con Stripe Checkout (REST API, Web, Mobile) | **X** | **A** | **X** | **L** | **X** | **X** |
| Alertas de emergencia por correo y alertas en Mobile | **X** | **A** | **X** | **L** | **X** | **X** |

### 6.2.3.3. Sprint Backlog 3

La siguiente tabla detalla la descomposición en tareas de las historias abordadas durante el **Sprint 3** en la Embedded Application, la Edge API, la REST API, la Web Application y la Mobile Application:

| Story Id | Story Title | Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| MS-05 | Detección de humo | T3-01 | Implementar el nodo de humo | Reconstruir `smoke-node` sobre Modest IoT Nano Framework con el sensor MQ-2 (calentamiento, conversión a ppm e histéresis de alarma), su paquete de telemetría y el cliente `EdgeApiGatewayClient`, con su simulación Wokwi. | 8 | Curi Marcelo, Angelo Marcio | DONE |
| MS-04 | Detección de intrusión | T3-02 | Implementar el nodo de intrusión | Implementar `intrusion-node` con el sensor PIR confirmado por lecturas consecutivas, el horario de atención en hora de Lima, el reloj DS3231 con sincronización NTP, la alarma local y el LED RGB de estado. | 8 | Diaz Gutierrez, Henry Kevin | DONE |
| MS-04 | Detección de intrusión | T3-03 | Simular el nodo de intrusión en Wokwi | Agregar el entorno `intrusion-node-wokwi` con el ESP32, el PIR, el reloj I2C, el buzzer y el LED RGB, y documentar su ejecución. | 6 | Esquivel León, Miguel Juan Diego | DONE |
| MS-06 | Medición de consumo de servicios | T3-04 | Implementar la medición de agua del nodo de consumo | Implementar `consumption-node` con el sensor YF-S201 (conteo de pulsos y fin de uso por tiempo), su paquete de telemetría, el cliente de la Edge API y su simulación Wokwi. | 8 | Araujo Ingunza, Renzo José | DONE |
| MS-06 | Medición de consumo de servicios | T3-05 | Implementar la medición eléctrica del nodo de consumo | Leer el contador de energía del PZEM-004T por Modbus-RTU en UART2 y agregar su chip personalizado de Wokwi. | 6 | Carranza Tesén, Joaquín Enrique | DONE |
| TS-18 | Almacenamiento de evidencia visual | T3-06 | Implementar el nodo de área común | Implementar `common-area-node` en el ESP32-CAM: captura de imagen ante movimiento en la microSD, reporte de movimiento a la Edge API y latido para mantenerse conectado. | 8 | Cordova Valdivia, Sebastián | DONE |
| MS-01, MS-02 | Identificación y autenticación del dispositivo | T3-07 | Autenticar los nodos con la clave común y su tipo | Usar una sola clave para todos los nodos de la galería (`EDGE_NODE_KEY`) con el `DEVICE_ID` fijo de cada nodo, y enviar el tipo del nodo (`NODE_DEVICE_TYPE`) al autenticarse. | 4 | Carranza Tesén, Joaquín Enrique | DONE |
| TS-26 | Sincronización de datos pendientes | T3-08 | Autenticar el Edge con su propia clave | Crear el agregado `EdgeGateway` con su clave en hash, el filtro `X-Edge-Key` en la REST API y el registro del Edge al iniciar la plataforma, retirando el JWT de usuario que vencía cada 24 horas. | 6 | Carranza Tesén, Joaquín Enrique | DONE |
| US-14, TS-11 | Registrar dispositivo IoT | T3-09 | Registrar los nodos detectados por el Edge | Crear `DetectedIoTDevice` y sus endpoints (`/detected-iot-devices`, registro y rechazo), el catálogo del Edge y el retiro de dispositivos; sincronizar el catálogo y reportar los nodos nuevos desde la Edge API. | 10 | Carranza Tesén, Joaquín Enrique | DONE |
| US-14, TS-11 | Registrar dispositivo IoT | T3-10 | Mostrar los nodos pendientes en la Web Application | Agregar la tarjeta de nodos pendientes, el diálogo de registro en un local y las acciones de rechazo y retiro en la vista de dispositivos. | 6 | Carranza Tesén, Joaquín Enrique | DONE |
| TS-15, TS-19 | Recepción de eventos y métricas | T3-11 | Restringir la telemetría del Edge a su galería | Aceptar en `POST /telemetry` solo las mediciones de dispositivos de la galería del Edge autenticado. | 3 | Carranza Tesén, Joaquín Enrique | DONE |
| US-44, TS-27 | Activar suscripción | T3-12 | Cobrar los planes con Stripe Checkout | Implementar `StripePaymentGateway`, la creación y confirmación de la sesión de pago en la REST API, la vista de pago completado en la Web Application y la apertura de Stripe desde la Mobile Application. | 10 | Curi Marcelo, Angelo Marcio | DONE |
| US-21, US-59, TS-17 | Alertas de intrusión y humo de la galería | T3-13 | Avisar por correo al administrador | Enviar por correo al Gallery Administrator las alertas de emergencia (intrusión, humo y temperatura), indicando cuando el local no tiene un inquilino asignado. | 4 | Curi Marcelo, Angelo Marcio | DONE |
| US-23, US-24, US-26, US-27, US-34, US-49 | Historial y detalle de incidentes, notificaciones | T3-14 | Mostrar alertas y notificaciones en la Mobile Application | Agregar la lista de alertas (galería o local según el rol), el detalle del incidente y la vista de notificaciones del inquilino. | 8 | Curi Marcelo, Angelo Marcio | DONE |
| — | Documentación de la Edge API | T3-15 | Documentar la Edge API con OpenAPI | Integrar `flask-openapi` para publicar la documentación de los endpoints de la Edge API. | 3 | Araujo Ingunza, Renzo José | DONE |
| TS-30, TS-33 | Alertas centralizadas y notificaciones push | T3-16 | Implementar el servicio de notificaciones | Enviar los correos con Resend y las notificaciones push con Firebase Cloud Messaging, registrando el token de cada dispositivo móvil. | 10 | Curi Marcelo, Angelo Marcio | IN PROGRESS |
| — | Actualización del informe | T3-17 | Actualizar el informe al Sprint 3 | Actualizar los Bounded Contexts del Capítulo IV, la sección 6.1 y registrar el Sprint 3. | 6 | Carranza Tesén, Joaquín Enrique | DONE |

El siguiente tablero, de elaboración propia a partir de la tabla anterior, resume el estado del **Sprint Backlog 3**: 16 de 17 tareas terminadas, que suman 104 de las 114 horas estimadas (91 %), y el servicio de notificaciones en progreso:

![Tablero del Sprint Backlog 3 (elaboración propia a partir del Sprint Backlog 3)](../../assets/sprints/sprint-3/sprint-backlog-3-board.png)

### 6.2.3.4. Development Evidence for Sprint Review

Durante el **Sprint 3** el trabajo bajo GitFlow se distribuyó en siete repositorios de la organización `VanguardTechIot`:

| Repository | URL | Main Branches Used in Sprint 3 |
| :--- | :--- | :--- |
| `storepulse-platform` | https://github.com/VanguardTechIot/storepulse-platform | `main` (`2.1.0`), `develop`, `release/2.0.0`, `release/2.1.0`, `feature/*` |
| `storepulse-web-application` | https://github.com/VanguardTechIot/storepulse-web-application | `main` (`3.1.0`), `develop`, `release/3.0.0`, `release/3.1.0`, `feature/*` |
| `storepulse-edge` | https://github.com/VanguardTechIot/storepulse-edge | `main` (`2.0.0`), `develop`, `release/2.0.0`, `feature/*` |
| `storepulse-mobile` | https://github.com/VanguardTechIot/storepulse-mobile | `main` (`2.0.1`), `develop`, `release/2.0.0`, `release/2.0.1`, `feature/*` |
| `storepulse-embdded-app` | https://github.com/VanguardTechIot/storepulse-embdded-app | `main` (`2.0.1`), `develop`, `release/2.0.0`, `release/2.0.1`, `feature/*` |
| `storepulse-landing-page` | https://github.com/VanguardTechIot/storepulse-landing-page | `main` (`2.1.0`), sin cambios en el sprint |
| `storepulse-report` | https://github.com/VanguardTechIot/storepulse-report | `main` (`3.2.0`), `develop`, `feature/*` |

La siguiente tabla reúne una muestra representativa de *commits* del Sprint 3 (Conventional Commits y ramas GitFlow):

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `storepulse-embdded-app` | `develop` | `6f232462f57d7b77d1d86ac72ce5a7165bd6be8f` | `feat(smoke-node): add mq-2 smoke node reporting to the edge` | — | 2026-11-19 |
| `storepulse-embdded-app` | `develop` | `2e34d5968952408bbf71b0da629ca847e6ac9fe2` | `feat(smoke-node): add SmokeSensor with mq-2 warm-up, ppm conversion and alarm hysteresis` | — | 2026-11-24 |
| `storepulse-embdded-app` | `develop` | `de0f30e34234128354a2a8cf14936290e6faffd0` | `feat(common-area-node): capture an image on motion and store it on the microsd` | — | 2026-11-20 |
| `storepulse-embdded-app` | `develop` | `ca674b02d3f041d2b1f320e05b56c13d5d5c662b` | `feat(common-area-node): send a heartbeat so the node stays connected without motion` | — | 2026-11-26 |
| `storepulse-embdded-app` | `develop` | `d101502100e53309490504816ecd2c26804ff920` | `feat(consumption-node): enhance WaterConsumptionSensor with pulse counting and flow reporting` | — | 2026-11-22 |
| `storepulse-embdded-app` | `develop` | `b684f72e6c77ccf88cca9de6a2d0a5c28ac13944` | `feat(consumption-node): read the PZEM-004T energy counter over Modbus-RTU` | — | 2026-11-27 |
| `storepulse-embdded-app` | `develop` | `158fd10773e7ffba5b9595617a36d22bb6174433` | `feat(intrusion-node): confirm intrusion from consecutive PIR readings` | — | 2026-11-24 |
| `storepulse-embdded-app` | `develop` | `2cec7998872581cca71428802f8b5460c493e184` | `feat(wokwi): add the intrusion node simulation with the ESP32 and the PIR sensor` | — | 2026-11-24 |
| `storepulse-embdded-app` | `develop` | `928dd35566a3b3c50cd32d45941a7ecc806f11a6` | `feat(smoke-node): send the node type when authenticating` | — | 2026-11-30 |
| `storepulse-platform` | `develop` | `3b94f1aaa67ba0ef1b361f695046ad0d8144a014` | `feat(iam): add edge gateway aggregate and api key` | — | 2026-11-30 |
| `storepulse-platform` | `develop` | `bf352538c99610fa656c07e098b6bd95fb3b32a5` | `feat(iam): authenticate the edge gateway with the X-Edge-Key header` | — | 2026-11-30 |
| `storepulse-platform` | `develop` | `3b5816219752b98d69b6446b8743a4a2b776dc98` | `feat(assets): record, register and reject detected nodes` | — | 2026-11-30 |
| `storepulse-platform` | `develop` | `e13c671d52ad9b401b07f1b2c0fff44fe0498904` | `feat(monitoring): accept edge telemetry only from devices of its gallery` | — | 2026-11-30 |
| `storepulse-platform` | `develop` | `e6f77bbd345381f4398b67450a08de9d6750c209` | `feat(safety): notify the gallery administrator of emergency alerts` | — | 2026-11-30 |
| `storepulse-platform` | `develop` | `337c64b76a72427b5c4df6c807831e09cba12a53` | `feat(subscriptions): charge plans through stripe checkout` | — | 2026-11-30 |
| `storepulse-edge` | `develop` | `b44409b800ac845acaea8c54dc20d446506f7a45` | `feat(api): integrate Flask OpenAPI for enhanced API documentation and update routes` | — | 2026-11-17 |
| `storepulse-edge` | `develop` | `451deaa1027a54cb434834c1dd8d3a28641266cb` | `feat(shared): authenticate the backend client with the edge key` | — | 2026-11-30 |
| `storepulse-edge` | `develop` | `7627fa95a54b30b4a69f41efb077c9d8cf3fb303` | `feat(iam): sync the gallery catalog and report detected nodes` | — | 2026-11-30 |
| `storepulse-edge` | `develop` | `86a59d7ed9ae8c19e54a7dcc9734e9f7ff0ee571` | `test(iam): cover gallery devices and detected nodes` | — | 2026-11-30 |
| `storepulse-web-application` | `develop` | `111fcba409f83dcaefd2dc162fbedeb4e24933e4` | `feat(resource-asset): register, reject and remove devices in the store` | — | 2026-11-30 |
| `storepulse-web-application` | `develop` | `af7851a1f3a986ae7afdc67c958fca3c6010f2d9` | `feat(resource-asset): show pending nodes and the remove action` | — | 2026-11-30 |
| `storepulse-web-application` | `develop` | `55cbe890572f8a207a197cf65c28613738d7d065` | `feat(subscriptions): pay plans through stripe checkout` | — | 2026-11-30 |
| `storepulse-mobile` | `develop` | `5bf566b5017f964cfa1ca5677590ca67bb13b1d8` | `feat(safety): add alerts list and incident detail views` | — | 2026-11-30 |
| `storepulse-mobile` | `develop` | `2a3643e8fb35993d67fc129c37db17f335d77634` | `feat(communication): add tenant notifications view` | — | 2026-11-30 |
| `storepulse-mobile` | `develop` | `3f0f4406175613a6b0ae8d35cd9158fec46b55f1` | `feat(subscriptions): pay plans through stripe checkout` | — | 2026-11-30 |
| `storepulse-mobile` | `develop` | `c27acb4171855489eafd8187ba1a68669c670045` | `build(android): upgrade gradle to 9.3.1 and the android gradle plugin to 9.1.1` | — | 2026-11-30 |

### 6.2.3.5. Testing Suite Evidence for Sprint Review

Las suites se ejecutaron sobre la rama `main` de cada repositorio, en las versiones publicadas al cierre del Sprint 3:

| Repositorio | Framework de Pruebas | Alcance Verificado | Resultado de Ejecución |
| :--- | :--- | :--- | :--- |
| `storepulse-platform` (`2.1.0`) | JUnit 5, Mockito, Spring Boot MockMvc y ArchUnit (`./mvnw test`) | 33 clases de prueba: reglas de dominio, servicios de aplicación, controladores REST, arranque del contexto y arquitectura por Bounded Context. Se agregan las reglas de los nodos detectados y el pago con Stripe Checkout. | **114 pruebas ejecutadas, 0 fallos, 0 errores, 0 omitidas (`BUILD SUCCESS`)** |
| `storepulse-web-application` (`3.1.0`) | Vitest (`ng test --watch=false`) | 23 archivos `.spec.ts` sobre entidades, *value objects*, *stores* con señales, interceptor IAM y manejo de errores de la API. | **23 archivos de prueba, 83 pruebas aprobadas** |
| `storepulse-edge` (`2.0.0`) | `unittest` de Python con el cliente de pruebas de Flask y SQLite temporal | Analítica local de extremo a extremo y, desde este sprint, la autenticación de nodos con la clave común, el reporte de nodos nuevos y la sincronización del catálogo de la galería. | **16 pruebas ejecutadas, OK (0 fallos)** |
| `storepulse-mobile` (`2.0.1`) | `flutter_test` | Reglas de dominio de IAM y Profiles, `SubscriptionViewModel` con el checkout de Stripe simulado y pruebas de *widgets*. | **13 pruebas en 4 archivos `.dart`** |

La siguiente tabla resume los casos de prueba agregados o actualizados en el Sprint 3:

| Test Id | Tipo | Archivo | Related Story | Escenario de aceptación / Verificación | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TS3-01 | Unitaria (Dominio) | `storepulse-platform/.../assets/.../DetectedIoTDeviceTest.java` | US-14, TS-11 | Un nodo detectado queda pendiente con su número de serie en mayúsculas, toma su tipo cuando lo reporta, vuelve a pendiente si se retira su dispositivo, no se rechaza si ya está registrado y conserva el rechazo al detectarse de nuevo (5 casos). | PASSED |
| TS3-02 | Unitaria (Aplicación) | `storepulse-platform/.../subscriptionspayments/.../SubscriptionCommandServiceImplTest.java` | US-44, TS-27 | Inicia el checkout con el precio del plan, activa la suscripción cuando la sesión está pagada, rechaza una sesión no pagada, no cobra dos veces la misma sesión y aísla las suscripciones de otro administrador (8 casos). | PASSED |
| TS3-03 | Integración (Edge) | `storepulse-edge/test/test_iam_gallery_devices.py` | MS-01, MS-02, TS-26 | Acepta un número de serie registrado sin importar mayúsculas, rechaza una clave incorrecta sin reportar el nodo, reporta un nodo desconocido una sola vez con su tipo y conserva el catálogo cuando la plataforma no responde (8 casos). | PASSED |
| TS3-04 | Unitaria (Mobile) | `storepulse-mobile/test/subscription_view_model_test.dart` | US-44, US-45 | Verifica el flujo de suscripción con el checkout de Stripe simulado y la separación de vistas por rol (3 casos). | PASSED |
| TS3-05 | Arquitectura / DDD | `storepulse-platform/.../ArchitectureTest.java` | TS-01 – TS-28 | Las nuevas dependencias entre IAM, Resource and Asset Management, Monitoring y Safety se mantienen a través de las fachadas de contexto (4 reglas ArchUnit). | PASSED |

### 6.2.3.6. Execution Evidence for Sprint Review

Durante la Sprint Review del **Sprint 3** se demostró el recorrido completo de un nodo nuevo, desde que se enciende hasta que su alerta llega al administrador y al inquilino:

1. **Embedded Application (`storepulse-embdded-app`)**: los nodos de humo, intrusión, consumo y área común se autentican en la Edge API con la clave común y su tipo, y envían su telemetría; el nodo de intrusión activa su alarma local fuera del horario de atención.
2. **Edge API (`storepulse-edge`)**: reporta a la REST API cada nodo desconocido como pendiente, evalúa localmente las reglas de seguridad y sincroniza la telemetría y el catálogo cada 30 segundos con su propia clave (`X-Edge-Key`).
3. **Web Application (`storepulse-web-application`)**: el administrador ve el nodo pendiente con su número de serie y su tipo, lo registra en un local o lo rechaza, y paga su plan con Stripe Checkout.
4. **REST API (`storepulse-platform`)**: acepta solo la telemetría de los dispositivos de la galería del Edge, genera la alerta, notifica al inquilino y envía por correo al administrador las alertas de emergencia.
5. **Mobile Application (`storepulse-mobile`)**: el administrador consulta las alertas de la galería y el inquilino las de su local, con su detalle y sus notificaciones.

**Evidencia de ejecución — Edge API (detección de un nodo nuevo)**

![Detección de un nodo nuevo en la Edge API](../../assets/sprints/sprint-3/execution-edge-node-detection.jpeg)

**Evidencia de ejecución — Web Application (nodos pendientes)**

![Nodos pendientes en la Web Application](../../assets/sprints/sprint-3/execution-web-pending-nodes.png)

**Evidencia de ejecución — Pago con Stripe Checkout**

![Pago de un plan con Stripe Checkout](../../assets/sprints/sprint-3/execution-stripe-checkout.png)

**Evidencia de ejecución — Mobile Application (alertas)**

![Alertas en la Mobile Application](../../assets/sprints/sprint-3/execution-mobile-alerts.jpg)

### 6.2.3.7. Services Documentation Evidence for Sprint Review

En el Sprint 3 se agregaron o modificaron los siguientes endpoints. Los demás se mantienen como se documentaron en la sección 6.2.2.7.

**Backend Desplegado**

[Ver Swagger API Documentation](https://storepulse-platform-production.up.railway.app/swagger-ui.html)

| Servicio | Método | Endpoint | Función | Autenticación |
|---|---|---|---|---|
| Resource and Asset Management | POST | **/api/v1/detected-iot-devices** | El Edge reporta un nodo desconocido; responde `202` si queda pendiente y `204` si ya está registrado. | `X-Edge-Key` |
| Resource and Asset Management | GET | **/api/v1/detected-iot-devices** | Lista los nodos pendientes de la galería del administrador. | JWT |
| Resource and Asset Management | POST | **/api/v1/detected-iot-devices/{id}/registration** | Registra el nodo pendiente en un local o un área común. | JWT |
| Resource and Asset Management | POST | **/api/v1/detected-iot-devices/{id}/rejection** | Rechaza el nodo pendiente. | JWT |
| Resource and Asset Management | GET | **/api/v1/iot-devices/edge-catalog** | Entrega al Edge el catálogo de dispositivos registrados de su galería. | `X-Edge-Key` |
| Resource and Asset Management | DELETE | **/api/v1/iot-devices/{iotDeviceId}** | Retira un dispositivo registrado, que vuelve a quedar pendiente. | JWT |
| Service Execution and Monitoring | POST | **/api/v1/telemetry** | Recibe la telemetría; con `X-Edge-Key` acepta solo dispositivos de la galería del Edge. | JWT o `X-Edge-Key` |
| Safety and Emergencies | GET | **/api/v1/safety-rules** | Entrega las reglas de seguridad al usuario o al Edge. | JWT o `X-Edge-Key` |
| Subscriptions and Payments | POST | **/api/v1/subscriptions/checkout-sessions** | Crea la sesión de Stripe Checkout del plan elegido y devuelve su URL. | JWT |
| Subscriptions and Payments | POST | **/api/v1/subscriptions/checkout-sessions/{sessionId}/confirmation** | Confirma con Stripe la sesión pagada y activa la suscripción. | JWT |

En la Edge API, la autenticación de nodos (`POST /api/v1/iam/authentications`) acepta la clave común de la galería y el tipo del nodo, y responde `200` (nodo registrado), `403` (nodo pendiente de registro) o `401` (clave incorrecta). La documentación OpenAPI de la Edge API se publica con `flask-openapi`.

### 6.2.3.8. Software Deployment Evidence for Sprint Review

Al cierre del **Sprint 3**, los productos de **StorePulse** se encuentran desplegados según su entorno de ejecución:

| Producto | Plataforma / Entorno | Versión / Tag | Enlace de Despliegue / Artefacto |
| :--- | :--- | :--- | :--- |
| **StorePulse Platform (REST API)** | Railway (`storepulse-platform-production`) + Swagger UI | `2.1.0` | https://storepulse-platform-production.up.railway.app/api/v1 |
| **StorePulse Web Application** | Firebase Hosting (`storepulse-web-app`) | `3.1.0` | https://storepulse-web-app.web.app |
| **StorePulse Landing Page** | GitHub Pages | `2.1.0` | https://vanguardtechiot.github.io/storepulse-landing-page/ |
| **StorePulse Mobile (Android)** | Firebase App Distribution (`storepulse-mobile`) | `2.0.1` | Distribución por invitación a los verificadores del equipo (APK Android) |
| **StorePulse Edge API** | Gateway en la red local de la galería (`python main.py`) | `2.0.0` | https://github.com/VanguardTechIot/storepulse-edge/releases/tag/2.0.0 |
| **StorePulse Embedded** | Nodos ESP32 (PlatformIO) y simulaciones Wokwi | `2.0.1` | https://github.com/VanguardTechIot/storepulse-embdded-app/releases/tag/2.0.1 |

La configuración de cada despliegue se describe en la sección 6.1.4. Las siguientes figuras muestran el despliegue de la REST API `2.1.0` en Railway, la publicación de la Web Application `3.1.0` en Firebase Hosting (versión `f6d116` del 30/11/2026, que reemplaza a la `2.0.0` del 10/11/2026) y la distribución de la Mobile Application `2.0.1`:

![Despliegue de la REST API 2.1.0 en Railway](../../assets/sprints/sprint-3/deployment-railway-2.1.0.jpeg)

![Publicación de la Web Application 3.1.0 en Firebase Hosting](../../assets/sprints/sprint-3/deployment-firebase-hosting-3.1.0.png)

La versión `2.0.1 (4)` de la Mobile Application se publicó en Firebase App Distribution el 30 de noviembre de 2026, con invitación a seis verificadores del equipo:

![Distribución de StorePulse Mobile 2.0.1 en Firebase App Distribution](../../assets/sprints/sprint-3/deployment-app-distribution-2.0.1.png)

### 6.2.3.9. Team Collaboration Insights during Sprint

En el **Sprint 3** la colaboración se concentró en la **Embedded Application**, donde los seis integrantes construyeron los cuatro nodos ESP32 en paralelo, cada uno en su rama `feature/*` y su entorno de PlatformIO. Sobre esa base, el equipo integró la conexión de nodos nuevos en la REST API, la Edge API y la Web Application, y el pago con Stripe Checkout en la REST API, la Web Application y la Mobile Application.

Las cifras corresponden al periodo del 16 al 30 de noviembre de 2026 y excluyen los merges:

| Repositorio | Autores | Commits | Releases publicados |
| :--- | :---: | :---: | :--- |
| `storepulse-embdded-app` | 6 | 72 | `2.0.0`, `2.0.1` |
| `storepulse-platform` | 2 | 10 | `2.0.0`, `2.1.0` |
| `storepulse-mobile` | 2 | 10 | `2.0.0`, `2.0.1` |
| `storepulse-edge` | 2 | 9 | `2.0.0` |
| `storepulse-web-application` | 2 | 6 | `3.0.0`, `3.1.0` |

En conjunto, el equipo registró **107 commits** en los cinco repositorios de producto durante el sprint. El 67 % se concentró en `storepulse-embdded-app`, con commits de los seis integrantes.

Las siguientes figuras muestran la sección **Insights > Pulse** de GitHub de cada repositorio con el periodo de un mes (30 de octubre al 30 de noviembre de 2026), que contiene el sprint completo; por ello, sus totales incluyen también commits de la última semana del Sprint 2 y superan los de la tabla anterior:

![GitHub Pulse del repositorio storepulse-embdded-app](../../assets/sprints/sprint-3/pulse-storepulse-embdded-app-tb2.png)

![GitHub Pulse del repositorio storepulse-platform](../../assets/sprints/sprint-3/pulse-storepulse-platform-tb2.png)

![GitHub Pulse del repositorio storepulse-mobile](../../assets/sprints/sprint-3/pulse-storepulse-mobile-tb2.png)

![GitHub Pulse del repositorio storepulse-edge](../../assets/sprints/sprint-3/pulse-storepulse-edge-tb2.png)

![GitHub Pulse del repositorio storepulse-web-application](../../assets/sprints/sprint-3/pulse-storepulse-web-application-tb2.png)
