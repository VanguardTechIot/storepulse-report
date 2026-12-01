# Capítulo VI: Product Implementation, Validation & Deployment

En este capítulo el equipo explica y evidencia el proceso de implementar, comprobar, desplegar y validar la solución
StorePulse, compuesta por el Landing Page, la Web Application del administrador, la Mobile Application del inquilino, la
REST API central, la Edge API y la Embedded Application del dispositivo IoT. Los procesos core del negocio (detección de
intrusión y humo, medición de consumo, facturación verificable) y los procesos de soporte (Identity and Access
Management, Profiles and Preferences, Subscriptions and Payments) se distribuyen entre estos productos digitales según
los Bounded Contexts definidos en el Capítulo IV. El capítulo se organiza en dos secciones: Software Configuration
Management, donde se fijan las decisiones y convenciones que mantienen la consistencia durante el ciclo de vida, y la
implementación por Sprints, donde se registran las evidencias de desarrollo, pruebas, despliegue y colaboración de cada
iteración.

## 6.1. Software Configuration Management

En esta sección el equipo establece las decisiones y convenciones que permitirán mantener la consistencia durante el
ciclo de vida de StorePulse. Se incluyen secciones internas para Software Development Environment Configuration, Source
Code Management, Source Code Style Guide & Conventions y Software Deployment Configuration. Al cierre del Sprint 3 las
convenciones cubren los seis productos digitales: Landing Page, Web Application, REST API, Edge API, Mobile Application
y Embedded Application.

### 6.1.1. Software Development Environment Configuration

A continuación se especifican los productos de software que el equipo utiliza para colaborar en el ciclo de vida de la
solución, agrupados por tipo de actividad. Para cada producto se indica su propósito dentro del proyecto y la ruta de
referencia (productos SaaS) o de descarga (productos que se ejecutan en el computador del integrante).

**Project Management**

| Producto | Propósito en el proyecto | Ruta |
|:---|:---|:---|
| Trello | Product Backlog y Sprint Backlogs: una tarjeta por Story con sus Story Points, organizadas en listas To Do, In Progress y Done. | https://trello.com |
| GitHub | Organización `VanguardTechIot`, que agrupa los repositorios del informe y de cada producto, con sus ramas GitFlow, tags y *releases*. | https://github.com/VanguardTechIot |

**Requirements Management**

| Producto | Propósito en el proyecto | Ruta |
|:---|:---|:---|
| UXPressia | Fichas de User Persona e Impact Maps de los Capítulos II y III. | https://uxpressia.com |
| Figma | Lean UX Canvas del Capítulo I. | https://www.figma.com |
| Markdown | Redacción de User Stories, criterios de aceptación en Gherkin y Product Backlog dentro del repositorio del informe. | https://www.markdownguide.org |

**Product UX/UI Design**

| Producto | Propósito en el proyecto | Ruta |
|:---|:---|:---|
| Figma | Style guidelines, wireframes, mock-ups y prototipos del Landing Page y de las aplicaciones. | https://www.figma.com |
| Structurizr | Diagramas C4 de nivel Context, Container y Deployment a partir del DSL del workspace. | https://structurizr.com |
| PlantUML (C4-PlantUML) | Component Diagrams, Class Diagrams y Database Diagrams de cada Bounded Context, renderizados desde los archivos `.puml` del repositorio. | https://plantuml.com |

**Software Development**

| Producto | Propósito en el proyecto | Ruta |
|:---|:---|:---|
| Visual Studio Code | Editor para el Landing Page (HTML5, CSS3, JavaScript), la Mobile Application en Flutter y el informe en Markdown. | https://code.visualstudio.com/download |
| WebStorm | IDE para la Web Application en Angular y TypeScript. | https://www.jetbrains.com/webstorm/download |
| Node.js (LTS) y npm | Ejecución de Angular CLI, Prettier y las herramientas de prueba del frontend. | https://nodejs.org/en/download |
| Angular CLI 22 | Generación de componentes, servicios y rutas de la Web Application, y construcción del artefacto de producción. | https://angular.dev/tools/cli |
| IntelliJ IDEA | IDE para la REST API en Java y Spring Boot. | https://www.jetbrains.com/idea/download |
| JDK 21 y Maven Wrapper | Compilación, pruebas y ejecución de la REST API (`./mvnw spring-boot:run`). | https://adoptium.net |
| MySQL 8 | Base de datos local de la REST API en el perfil `dev`. | https://dev.mysql.com/downloads |
| PyCharm | IDE para la Edge API en Python y Flask. | https://www.jetbrains.com/pycharm/download |
| Python 3 y pip | Ejecución de la Edge API y de sus dependencias (`requirements.txt`). | https://www.python.org/downloads |
| Flutter SDK y Android Studio | Desarrollo de la Mobile Application en Dart, emulador de Android y compilación del APK. | https://docs.flutter.dev/get-started/install |
| CLion y PlatformIO | Desarrollo, compilación y grabación del firmware de los nodos ESP32. | https://platformio.org/install |
| Wokwi | Simulación de los nodos ESP32 con sus sensores y actuadores antes de grabarlos en el hardware. | https://wokwi.com |
| Git y git-flow | Control de versiones distribuido y extensión para abrir y cerrar las ramas de GitFlow, también disponible como plugin Git Flow en los IDE de JetBrains. | https://git-scm.com/downloads |
| Railway | Despliegue de la REST API y de su base de datos MySQL. | https://railway.com |
| Firebase | Hosting de la Web Application, App Distribution de la Mobile Application y envío de correos con la extensión Trigger Email. | https://console.firebase.google.com |
| Stripe (modo de prueba) | Pasarela de pagos de los planes de suscripción mediante Stripe Checkout. | https://dashboard.stripe.com |

**Software Testing**

| Producto | Propósito en el proyecto | Ruta |
|:---|:---|:---|
| Cucumber.js y Playwright | Acceptance Tests del Landing Page a partir de archivos `.feature` en Gherkin derivados de los criterios de aceptación de la sección 3.1. | https://cucumber.io · https://playwright.dev |
| Vitest | Unit Tests de componentes y servicios de la Web Application, incluido en el proyecto Angular. | https://vitest.dev |
| JUnit 5, Mockito, H2 y ArchUnit | Unit Tests del dominio, pruebas de controladores y pruebas de arquitectura de la REST API, con una base H2 en memoria. | https://junit.org/junit5 · https://www.archunit.org |
| unittest (Python) | Pruebas del dominio, de la aplicación y de los endpoints de la Edge API (`python -m unittest discover -s test`). | https://docs.python.org/3/library/unittest.html |
| flutter_test | Unit Tests y pruebas de *widgets* de la Mobile Application (`flutter test`). | https://docs.flutter.dev/testing |
| Swagger UI (springdoc-openapi) | Prueba manual y documentación de los endpoints de la REST API desplegada. | https://springdoc.org |

**Software Documentation**

| Producto | Propósito en el proyecto | Ruta |
|:---|:---|:---|
| Markdown y GitHub | Redacción y versionamiento del informe en el repositorio `storepulse-report`. | https://github.com/VanguardTechIot/storepulse-report |

### 6.1.2. Source Code Management

El equipo utiliza **GitHub** como plataforma y sistema de control de versiones, bajo la organización `VanguardTechIot`. Cada producto digital de la solución cuenta con su propio repositorio, de modo que su ciclo de versiones y sus pruebas sean independientes. Los repositorios de la REST API, la Edge API y la Mobile Application incluyen el proyecto junto con sus pruebas unitarias, de integración y de arquitectura.

| Producto | Repositorio | Estado al cierre del Sprint 3 |
|:---|:---|:---|
| Informe del proyecto | https://github.com/VanguardTechIot/storepulse-report | Activo. Capítulos en Markdown, diagramas `.puml` y `.dsl` con su copia `.svg` local para la exportación a PDF, y evidencias. |
| Landing Page | https://github.com/VanguardTechIot/storepulse-landing-page | Activo. Sitio estático en HTML5, CSS3 y JavaScript; versión `2.1.0` publicada en GitHub Pages. |
| Frontend Web Application | https://github.com/VanguardTechIot/storepulse-web-application | Activo. Angular organizado por Bounded Contexts; versión `3.1.0` publicada en Firebase Hosting. |
| REST API (Web Services) | https://github.com/VanguardTechIot/storepulse-platform | Activo. Java 21 y Spring Boot 4 organizados por Bounded Contexts; versión `2.1.0` desplegada en Railway. |
| Edge API | https://github.com/VanguardTechIot/storepulse-edge | Activo. Python y Flask con SQLite; versión `2.0.0` ejecutada en el gateway de la galería. |
| Mobile Application | https://github.com/VanguardTechIot/storepulse-mobile | Activo. Flutter para Gallery Administrator y Tenant; versión `2.0.1` distribuida con Firebase App Distribution. |
| Embedded Application | https://github.com/VanguardTechIot/storepulse-embdded-app | Activo. Firmware C++ para ESP32 con PlatformIO y simulaciones Wokwi; versión `2.0.1`. |

**Workflow de control de versiones: GitFlow**

El equipo aplica GitFlow según el modelo de ramificación propuesto por Vincent Driessen. Las ramas y sus reglas son las siguientes:

| Rama | Propósito | Regla |
|:---|:---|:---|
| `main` | Versión estable de cada producto. Solo recibe fusiones desde `release/*` y `hotfix/*`. | Cada fusión se etiqueta con su versión semántica (`2.1.0`). Es la rama desde la que se despliega. |
| `develop` | Rama de integración. Contiene el trabajo validado del Sprint en curso. | Recibe las ramas `feature/*`; no se hace *commit* directo. |
| `feature/<bounded-context>-<short-description>` | Una rama por funcionalidad del Sprint Backlog, creada desde `develop`. | Ejemplos: `feature/subscriptions-stripe-checkout`, `feature/edge-gateway-key`. Se fusiona con `--no-ff` y se elimina al cerrarse. |
| `release/<major>.<minor>.<patch>` | Preparación de una versión al cierre del Sprint, creada desde `develop`. Solo admite correcciones y el ajuste de la versión (`package.json`, `pom.xml`, `pubspec.yaml`). | Ejemplo: `release/2.1.0`. Se fusiona en `main`, se etiqueta y vuelve a `develop`. |
| `hotfix/<major>.<minor>.<patch>` | Corrección urgente sobre una versión ya publicada, creada desde `main`. | Ejemplo: `hotfix/0.1.1`. Se fusiona en `main` y en `develop`. |

En el repositorio del informe las ramas `feature/` toman el nombre de la sección o del grupo de secciones que modifican (`feature/bounded-contexts-sprint-3`, `feature/configuration-management-sprint-3`). Las ramas se abren y se cierran con la extensión git-flow, ya sea desde el plugin Git Flow de los IDE de JetBrains (IntelliJ IDEA para la REST API, PyCharm para la Edge API, WebStorm para la Web Application y CLion para la Embedded Application) o desde la terminal de Visual Studio Code (Mobile Application e informe). Al cerrarse, cada rama `feature/*` se fusiona en `develop` con `--no-ff`, de modo que el historial conserva el grupo de *commits* de cada funcionalidad.

**Versionamiento semántico**

Las versiones de cada producto siguen **Semantic Versioning 2.0.0** con el formato `MAJOR.MINOR.PATCH`:

- `MAJOR` se incrementa ante cambios incompatibles o al cerrar una entrega con un alcance nuevo; por ejemplo, la autenticación del Edge con su propia clave cambió el contrato entre la Edge API y la REST API, por lo que ambas pasaron a `2.0.0`.
- `MINOR` se incrementa al agregar funcionalidad compatible, como el pago con Stripe Checkout (`2.1.0` de la REST API y `3.1.0` de la Web Application).
- `PATCH` se incrementa en correcciones o mantenimiento compatibles, como la actualización de Gradle de la Mobile Application (`2.0.1`).

Hasta el Sprint 1 los tags llevaban el prefijo `v` (`v0.1.0`); desde el Sprint 2 todos los repositorios usan el número de versión sin prefijo (`2.0.0`). Las versiones publicadas en cada Sprint son las siguientes:

| Sprint | Producto | Versión (tag) | Fecha | Contenido |
|:---|:---|:---|:---|:---|
| 1 | Landing Page | `1.0.0` | 08/10/2026 | Primera versión completa del sitio informativo. |
| 1 | Web Application | `v0.1.0` | 09/10/2026 | Primera versión con los nueve Bounded Contexts del administrador. |
| 1 | Web Application | `v0.1.1` | 09/10/2026 | Configuración de Firebase Hosting y de la URL de la API para producción. |
| 2 | REST API | `1.0.0` | 10/11/2026 | Primera versión de la plataforma central desplegada en Railway con MySQL. |
| 2 | Web Application | `2.0.0` | 10/11/2026 | Integración con la REST API real, retirando la API simulada. |
| 2 | Landing Page | `2.0.0` | 10/11/2026 | Acceso a la Web Application desde la barra de navegación y el pie de página, y fotos del equipo actualizadas. |
| 2 | Landing Page | `2.1.0` | 15/11/2026 | Sección del video del producto, términos y condiciones, y enlaces al registro de la Web Application. |
| 2 | Edge API | `1.0.0` | 15/11/2026 | IAM de dispositivos, persistencia local, reglas de seguridad y analítica local. |
| 2 | Edge API | `1.0.1` | 15/11/2026 | README con la arquitectura, la instalación, los Bounded Contexts y los endpoints. |
| 2 | Mobile Application | `1.0.0` | 15/11/2026 | Primera versión para Gallery Administrator y Tenant, con branding StorePulse y Material 3. |
| 2 | Mobile Application | `1.0.1` | 15/11/2026 | README con la arquitectura, la instalación, las funcionalidades y las rutas. |
| 3 | REST API | `2.0.0` | 30/11/2026 | Clave propia del Edge (`X-Edge-Key`) y registro de los nodos detectados por el Edge. |
| 3 | REST API | `2.1.0` | 30/11/2026 | Pago de planes con Stripe Checkout y correo de las alertas de emergencia al administrador. |
| 3 | Edge API | `2.0.0` | 30/11/2026 | Autenticación con la clave del Edge, clave común de los nodos y reporte de nodos nuevos. |
| 3 | Web Application | `3.0.0` | 30/11/2026 | Registro, rechazo y retiro de los nodos pendientes detectados por el Edge. |
| 3 | Web Application | `3.1.0` | 30/11/2026 | Pago de planes con Stripe Checkout. |
| 3 | Embedded Application | `2.0.0` | 30/11/2026 | Primera versión en `main`: cuatro nodos ESP32 con PlatformIO, simulaciones Wokwi y autenticación con el tipo de nodo. |
| 3 | Embedded Application | `2.0.1` | 30/11/2026 | Mantenimiento: retiro de un archivo compartido sin uso y README actualizado. |
| 3 | Mobile Application | `2.0.0` | 30/11/2026 | Alertas de seguridad, notificaciones del inquilino y pago con Stripe Checkout. |
| 3 | Mobile Application | `2.0.1` | 30/11/2026 | Mantenimiento: Gradle 9.3.1 y Android Gradle Plugin 9.1.1. |

Cada tag cuenta con su *release* en GitHub, con las notas de la versión organizadas en funcionalidades, correcciones y compatibilidad.

**Mensajes de commit: Conventional Commits**

Los mensajes de commit siguen la especificación **Conventional Commits** con la estructura `<type>(<scope>): <description>`, redactados en inglés, en modo imperativo y con un máximo de 72 caracteres en la primera línea. El `scope` corresponde al Bounded Context o a la sección afectada. Cada *commit* agrupa un cambio pequeño y coherente, en lugar de un único *commit* por funcionalidad.

| Tipo | Uso | Ejemplo |
|:---|:---|:---|
| `feat` | Nueva funcionalidad. | `feat(subscriptions): charge plans through stripe checkout` |
| `fix` | Corrección de un defecto. | `fix(landing): correct broken image paths` |
| `docs` | Cambios en documentación o en el informe. | `docs(safety-and-emergencies): add the emergency email and the mobile alerts` |
| `style` | Formato sin cambio de comportamiento. | `style(landing): apply prettier to css files` |
| `refactor` | Reestructuración sin cambio funcional. | `refactor(iam): send the recovery code through the shared email sender` |
| `test` | Agregado o corrección de pruebas. | `test(subscriptions): fake the stripe checkout in the view model test` |
| `build` | Dependencias y configuración de compilación. | `build(android): upgrade gradle to 9.3.1 and the android gradle plugin to 9.1.1` |
| `chore` | Tareas de mantenimiento que no afectan el código fuente. | `chore: ignore .idea directory` |

### 6.1.3. Source Code Style Guide & Conventions

Toda la nomenclatura del código fuente (identificadores, archivos, rutas, mensajes de commit y archivos `.feature`) se escribe en **inglés**, de acuerdo con el Ubiquitous Language definido en la sección 2.5. Los comentarios del código también se escriben en inglés y solo cuando aportan información, describiendo qué hace la clase o el método. A continuación se indican las guías adoptadas para los lenguajes en uso y las convenciones principales que el equipo aplica.

| Lenguaje / Artefacto | Guía adoptada | Convenciones principales |
|:---|:---|:---|
| HTML5 | W3Schools HTML Style Guide and Coding Conventions; Google HTML/CSS Style Guide | Elementos y atributos en minúsculas; etiquetas siempre cerradas; atributos entre comillas dobles; etiquetas semánticas (`header`, `nav`, `main`, `section`, `footer`); atributo `alt` en todas las imágenes; `id` corto y descriptivo en cada sección o elemento clave (`energy-card`, `pay-button`); indentación de 2 espacios. |
| CSS3 | Google HTML/CSS Style Guide; metodología BEM | Nombres de clase en `kebab-case` con bloques, elementos y modificadores (`plan-card__price--highlighted`); variables CSS y tokens del tema para los colores y tipografías del style guide; estilos comunes en `shared/` sin duplicarlos entre contextos; una declaración por línea. |
| JavaScript | Google JavaScript Style Guide | `camelCase` para variables y funciones, `PascalCase` para clases, `UPPER_SNAKE_CASE` para constantes; `const` por defecto y `let` cuando se reasigna, nunca `var`; comillas simples; punto y coma obligatorio. |
| TypeScript y Angular | Google TypeScript Style Guide; Angular coding style guide | Componentes *standalone* con sus archivos `.ts`, `.html` y `.css` separados; archivos en `kebab-case`; clases en `PascalCase`; `inject()`, `input()`/`output()`, signals y `ChangeDetectionStrategy.OnPush`; control de flujo `@if`/`@for`; formato con Prettier (`printWidth` 100, comillas simples) y `.editorconfig` del repositorio (2 espacios, UTF-8, salto de línea final). |
| Java y Spring Boot | Google Java Style Guide; convenciones de Spring Boot | Paquetes en minúsculas por Bounded Context (`domain`, `application`, `infrastructure`, `interfaces`); clases en `PascalCase` con sufijos de su rol (`CommandServiceImpl`, `Controller`, `Resource`, `Assembler`); `record` para comandos, consultas, recursos y value objects; inyección por constructor; indentación de 4 espacios; endpoints REST en plural y `kebab-case` bajo `/api/v1`; documentación OpenAPI con `@Operation`. |
| Python y Flask | PEP 8; PEP 257 | Módulos y funciones en `snake_case`, clases en `PascalCase`, constantes en `UPPER_SNAKE_CASE`; indentación de 4 espacios; *docstrings* PEP 257 en módulos, clases y funciones públicas; un *blueprint* de Flask por Bounded Context; configuración leída de `.env.<APP_ENV>`. |
| Dart y Flutter | Effective Dart; reglas de `flutter_lints` | Archivos en `snake_case`, clases en `PascalCase`, variables y métodos en `camelCase`; `const` en los *widgets* inmutables; estado con Cubit (`flutter_bloc`) y dependencias con `get_it`; análisis estático con `analysis_options.yaml` (`package:flutter_lints/flutter.yaml`). |
| C++ (ESP32 / PlatformIO) | Google C++ Style Guide | Clases en `PascalCase`, métodos y variables en `camelCase`, constantes y macros en `UPPER_SNAKE_CASE`; un entorno de PlatformIO por nodo (`smoke-node`, `consumption-node`, `intrusion-node`, `common-area-node`); credenciales en `include/Secrets.h`, excluido del repositorio. |
| Gherkin (archivos `.feature`) | Gherkin Conventions for Readable Specifications | Un archivo por Story, nombrado como la Story (`subscription-plans.feature`); `Feature` con la descripción *As a / I want / So that*; escenarios en tiempo presente y tercera persona; un `When` por escenario; sin detalles de interfaz. |
| PlantUML (diagramas) | PlantUML Language Reference; C4-PlantUML | Un archivo `.puml` por diagrama, numerado según su orden en la sección; nombres de componentes iguales a las clases del código; su copia `.svg` se regenera en cada cambio para la exportación a PDF. |
| Markdown (informe) | Markdown Guide | Un archivo por sección numerada; encabezados ATX; tablas con alineación explícita; imágenes referenciadas desde `assets/` con texto alternativo. |

Los archivos de configuración con secretos (`.env`, `.env.development`, `.env.production` e `include/Secrets.h`) no se versionan; cada repositorio publica una plantilla (`.env.example` o la tabla de valores del README) con las variables necesarias.

### 6.1.4. Software Deployment Configuration

En esta sección se especifica la configuración del despliegue de la solución y los pasos necesarios para que, a partir de los repositorios de código fuente, se publique cada producto digital. El principio general es que el despliegue se realiza desde la rama `main` de cada repositorio, de modo que lo publicado corresponda siempre a una versión etiquetada.

| Producto | Hosting / Entorno | URL pública o artefacto | Origen del despliegue |
|:---|:---|:---|:---|
| Landing Page | GitHub Pages | https://vanguardtechiot.github.io/storepulse-landing-page/ | Rama `main` de `storepulse-landing-page` |
| Frontend Web Application | Firebase Hosting (proyecto `storepulse-web-app`) | https://storepulse-web-app.web.app | Compilación de producción de la rama `main` de `storepulse-web-application` |
| REST API | Railway (servicio `storepulse-platform` y base de datos MySQL) | https://storepulse-platform-production.up.railway.app/api/v1 | Repositorio `storepulse-platform`, construido por Railway |
| Mobile Application | Firebase App Distribution (proyecto `storepulse-mobile`) | APK de Android para los verificadores invitados | Compilación de la rama `main` de `storepulse-mobile` |
| Edge API | Gateway en la red local de la galería | `http://<ip-del-gateway>:5000/api/v1` | Rama `main` de `storepulse-edge` |
| Embedded Application | Nodos ESP32 de la galería | Firmware grabado en cada nodo | Rama `main` de `storepulse-embdded-app` |

**Landing Page (GitHub Pages)**

1. El sitio se compone de archivos HTML, CSS y JavaScript sin paso de compilación, ubicados en la raíz del repositorio `storepulse-landing-page`.
2. GitHub Pages publica sobre HTTPS el contenido de la rama `main`, por lo que cada fusión de una rama `release/*` en `main` actualiza el sitio sin pasos adicionales.
3. Los enlaces de acceso del Landing Page apuntan a las rutas de inicio de sesión y registro de la Web Application.

**Frontend Web Application (Firebase Hosting)**

1. Desde la rama `main`, el proyecto se construye con `npm ci && npx ng build`, que genera el artefacto de producción en `dist/storepulse-web-application/browser`.
2. El archivo `firebase.json` define ese directorio como carpeta pública y una regla de reescritura de todas las rutas hacia `index.html`, de modo que las rutas de Angular (por ejemplo `/profile`) no respondan 404 al recargar la página. El archivo `.firebaserc` asocia el repositorio con el proyecto `storepulse-web-app`.
3. La publicación se realiza con Firebase CLI mediante `firebase deploy --only hosting`, con una cuenta autorizada en el proyecto.
4. La URL base de la API se define en los archivos de entorno de Angular: `environment.development.ts` apunta a la REST API local (`http://localhost:8080/api/v1`) y `environment.ts`, que se usa en la compilación de producción, apunta a la REST API desplegada en Railway.

En el Sprint 1 la Web Application consumía una API simulada con json-server publicada en Render. Desde el Sprint 2 esa API se retiró y la aplicación consume exclusivamente la REST API real.

**REST API (Railway)**

1. Railway detecta el proyecto Maven del repositorio `storepulse-platform`, lo construye sobre Java 21 y lo vuelve a desplegar cada vez que se integra un cambio en la rama configurada.
2. El servicio se conecta a una base de datos MySQL administrada en el mismo proyecto de Railway, con un volumen persistente. Las tablas se generan a partir de los agregados (`ddl-auto=update`).
3. La configuración se define en las variables del servicio, con el perfil `SPRING_PROFILES_ACTIVE=prod`, que no tiene valores por defecto:

| Variable | Propósito |
|:---|:---|
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | Conexión a la base de datos MySQL de Railway. |
| `JWT_SECRET`, `JWT_EXPIRATION_MINUTES` | Clave de firma (Base64, al menos 256 bits) y vigencia de los tokens de acceso. |
| `EDGE_BOOTSTRAP_KEY`, `EDGE_BOOTSTRAP_ADMIN_EMAIL` | Clave del Edge de la galería y correo de su administrador, registrados al iniciar la plataforma. |
| `STRIPE_SECRET_KEY` | Clave secreta de Stripe (modo de prueba) para crear y confirmar las sesiones de Stripe Checkout. |
| `FIREBASE_CREDENTIALS_PATH`, `FIREBASE_MAIL_COLLECTION` | Cuenta de servicio y colección de Firestore desde la que la extensión Trigger Email envía los correos. |
| `CORS_ALLOWED_ORIGINS` | Orígenes autorizados a consumir la API desde el navegador (la Web Application en Firebase Hosting). |
| `DEMO_DATA_ENABLED` | Registro de la galería de demostración en el primer inicio. |

4. La documentación OpenAPI queda publicada en https://storepulse-platform-production.up.railway.app/swagger-ui.html.

**Mobile Application (Firebase App Distribution)**

1. Desde la rama `main`, la aplicación se compila con `flutter build apk --release`. La URL de la API se define en tiempo de compilación con `--dart-define=API_BASE_URL=<url>` y, si no se indica, apunta a la REST API desplegada en Railway.
2. El APK generado en `build/app/outputs/flutter-apk/app-release.apk` se sube a Firebase App Distribution en el proyecto `storepulse-mobile`, con una nota breve de la versión.
3. Los verificadores invitados reciben el enlace de descarga por correo e instalan la aplicación en sus dispositivos Android.

**Edge API (gateway de la galería)**

1. En el gateway de la galería (una laptop o una Raspberry Pi en la misma red que los nodos), se clona la rama `main` de `storepulse-edge` y se instalan las dependencias con `pip install -r requirements.txt`.
2. Se copia `.env.example` como `.env.production` y se define `APP_ENV=production`. Las variables principales son `BACKEND_API_URL` (REST API en Railway), `BACKEND_EDGE_KEY` (el mismo valor que `EDGE_BOOTSTRAP_KEY` de la REST API), `EDGE_NODE_KEY` (clave común grabada en los nodos) y `JWT_SECRET` (el mismo valor que el de la REST API).
3. El servicio se inicia con `python main.py` y escucha en `0.0.0.0:5000`, de modo que los nodos de la red local lo alcancen. Guarda su información en SQLite y se sincroniza con la REST API cada 30 segundos.

**Embedded Application (nodos ESP32)**

1. Desde la rama `main` de `storepulse-embdded-app`, se crea `include/Secrets.h` con la red WiFi de la galería, la URL de la Edge API, el `DEVICE_ID` del nodo y la clave común (`API_KEY`, igual a `EDGE_NODE_KEY` de la Edge API).
2. Con PlatformIO se compila y graba el entorno de cada nodo, por ejemplo `pio run -e smoke-node -t upload`, y se verifica con el monitor serie a 115200 baudios.
3. Al encenderse, el nodo se autentica en la Edge API. Si aún no está registrado, el Edge lo reporta como pendiente y el administrador lo registra en un local desde la Web Application.

**Deployment Diagram**

El siguiente Deployment Diagram de C4 Model, presentado en la sección 4.1.3.4, resume la distribución física de los
contenedores sobre los nodos de la solución: el dispositivo ESP32 y el Edge Device dentro de la galería comercial, y la
REST API, la base de datos y el Landing Page en la nube, consumidos desde el computador del administrador y el teléfono
del inquilino.

![StorePulse - Deployment Diagram](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/04-storepulse-deployment.puml)
