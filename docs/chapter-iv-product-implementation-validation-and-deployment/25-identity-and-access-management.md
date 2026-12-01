## 4.2. Tactical-Level Domain-Driven Design

### 4.2.1. Bounded Context: Identity and Access Management

El **Bounded Context de Identity and Access Management** es transversal a StorePulse. Su responsabilidad es proporcionar una identidad confiable a los demás Bounded Contexts: administra el registro, el inicio y cierre de sesión, la recuperación de contraseña y la autorización basada en roles (Gallery Administrator y Tenant) de todos los usuarios de la plataforma. Desde el Sprint 3 también identifica al **Edge Gateway** de cada galería, que se autentica con su propia clave en lugar del token de un usuario.

Este contexto delimita su alcance a la identidad y el acceso. La información de perfil (nombre, foto, datos de contacto) pertenece a **Profiles and Preferences**; este Bounded Context solo conserva lo estrictamente necesario para autenticar y autorizar.

#### 4.2.1.1. Domain Layer

La **Domain Layer** contiene el núcleo de las reglas de negocio del contexto. Se identifican cuatro agregados raíz, sus objetos de valor, enumeraciones, interfaces de repositorio y eventos de dominio.

##### Aggregates, Entities and Value Objects

| Nombre | Categoría | Propósito y reglas de negocio |
|---|---|---|
| `UserAccount` | Aggregate Root | Representa la cuenta de acceso de un usuario. Mantiene su correo, contraseña protegida, rol y estado, y permite registrarse, iniciar sesión, cerrar sesión y desactivarse. |
| `PasswordRecovery` | Aggregate Root | Representa el proceso de recuperación de contraseña de un usuario: genera el código de 6 dígitos, valida su vigencia (15 minutos) y su uso único, y coordina el cambio de contraseña. |
| `UnauthorizedAccessAttempt` | Aggregate Root | Registra un intento de acceso que no cumplió con el rol requerido para una operación. |
| `EdgeGateway` | Aggregate Root | Representa el Edge Gateway instalado en una galería. Mantiene su nombre, la galería a la que pertenece y el hash SHA-256 de su API key, que no vence; con ella el Edge envía telemetría, reporta los nodos que detecta y lee el catálogo de dispositivos de su galería. |
| `UserId` | Value Object | Encapsula el identificador de una cuenta de usuario. |
| `Email` | Value Object | Encapsula y valida el correo utilizado como identificador de inicio de sesión. |
| `PasswordHash` | Value Object | Representa únicamente la contraseña ya protegida; la contraseña en texto plano no forma parte del modelo persistido. |
| `PasswordResetCode` | Value Object | Encapsula el código de 6 dígitos utilizado para confirmar una recuperación de contraseña. |
| `EdgeApiKey` | Value Object | Encapsula la API key en texto plano del Edge Gateway; exige al menos 32 caracteres y solo expone su hash SHA-256, que es lo que se persiste. |

##### Enumeraciones del dominio

| Enumeración | Valores representados | Propósito |
|---|---|---|
| `Role` | `GALLERY_ADMINISTRATOR`, `TENANT` | Determina qué puede ver y hacer un usuario autenticado (vista consolidada del inmueble o vista de su propio local). |
| `UserStatus` | `ACTIVE`, `INACTIVE` | Controla si una cuenta puede iniciar sesión. |

##### Reglas y operaciones principales

| Elemento | Operaciones principales |
|---|---|
| `UserAccount` | Registrarse validando correo único y complejidad mínima de contraseña; iniciar sesión validando credenciales; cerrar sesión; desactivarse. |
| `PasswordRecovery` | Generar código de 6 dígitos vigente 15 minutos; rechazar el código si está vencido o ya fue utilizado; confirmar el cambio de contraseña y marcar el código como usado. |
| `UnauthorizedAccessAttempt` | Registrar el intento cuando una solicitud autenticada falla el chequeo de rol requerido. |
| `EdgeGateway` | Registrarse al arrancar la REST API con la clave de `EDGE_BOOTSTRAP_KEY`, vinculado a la galería del administrador de `EDGE_BOOTSTRAP_ADMIN_EMAIL` (si la clave ya existe, se reutiliza); autenticarse buscando el hash de la clave recibida en la cabecera `X-Edge-Key`. |

##### Repository Abstractions

| Interfaz | Responsabilidad |
|---|---|
| `IUserAccountRepository` | Guardar, buscar por identificador y buscar por correo una cuenta de usuario. |
| `IPasswordRecoveryRepository` | Guardar una recuperación, buscar la recuperación activa de un usuario y buscar por código. |
| `IUnauthorizedAccessAttemptRepository` | Guardar y recuperar los intentos no autorizados asociados a un usuario. |
| `IEdgeGatewayRepository` | Guardar un Edge Gateway y buscarlo por el hash de su API key. |

##### Domain Events

| Evento | Origen | Propósito |
|---|---|---|
| `UserRegisteredEvent` | `UserAccount` | Representa el registro de una nueva cuenta de usuario. Habilita la creación automática del perfil correspondiente en Profiles and Preferences. |
| `UserSignedInEvent` | `UserAccount` | Representa el inicio de sesión exitoso de un usuario. |
| `SessionEndedEvent` | `UserAccount` | Representa el cierre de sesión de un usuario. |
| `PasswordResetRequestedEvent` | `PasswordRecovery` | Representa la solicitud de recuperación de contraseña. |
| `PasswordResetCodeGeneratedEvent` | `PasswordRecovery` | Representa la generación del código de 6 dígitos que debe enviarse al usuario. |
| `PasswordChangedEvent` | `PasswordRecovery` | Representa el cambio exitoso de contraseña. |
| `UnauthorizedAccessAttemptLoggedEvent` | `UnauthorizedAccessAttempt` | Representa el registro de un intento de acceso no autorizado. |

#### 4.2.1.2. Interface Layer

La **Interface Layer** expone las capacidades de Identity and Access Management hacia la Web Application, la Mobile Application y el Edge Gateway. La comunicación se realiza mediante la **REST API**, utilizando HTTPS y JSON.

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| `AuthenticationController` | Spring Boot | Expone el registro, inicio de sesión y cierre de sesión. |
| `PasswordRecoveryController` | Spring Boot | Expone la solicitud y confirmación de recuperación de contraseña. |
| Identity & Access UI | Angular | Permite al Gallery Administrator registrarse, iniciar sesión y recuperar su contraseña. |
| Identity & Access UI | Flutter / Dart | Permite al Tenant registrarse, iniciar sesión y recuperar su contraseña desde la aplicación móvil. |
| `EdgeGatewayAuthorizationFilter` | Spring Security Filter | Autentica al Edge Gateway a partir de la cabecera `X-Edge-Key` con el rol `EDGE_GATEWAY`. Ese rol solo permite `POST /telemetry`, `POST /detected-iot-devices`, `GET /safety-rules` y `GET /iot-devices/edge-catalog`; el resto de los endpoints exige el token de un usuario. |

La interfaz no concentra reglas de negocio: recibe las solicitudes externas y las dirige hacia los componentes de aplicación correspondientes.

#### 4.2.1.3. Application Layer

La **Application Layer** coordina los casos de uso de Identity and Access Management y actúa como intermediaria entre los controladores y el modelo de dominio.

| Componente | Responsabilidad |
|---|---|
| `Command Handlers` | Coordinar el registro, inicio de sesión, cierre de sesión y recuperación de contraseña. |
| `Query Handlers` | Resolver consultas de sesión y de información básica del usuario requerida por otros componentes. |
| `Identity & Access Domain` | Ejecutar las reglas y operaciones definidas en el dominio. |
| `Repository Implementations` | Persistir los cambios mediante las abstracciones de repositorio. |
| `ApplicationReadyEventHandler` | Registra el Edge Gateway configurado en `EDGE_BOOTSTRAP_KEY` y `EDGE_BOOTSTRAP_ADMIN_EMAIL` cuando la REST API termina de arrancar, sin pasos manuales. |
| `IPasswordHasher` / `ITokenService` | Contratos de salida (Outbound Service Contracts) que desacoplan el dominio de la tecnología concreta de hashing y de generación de tokens; sus implementaciones concretas se ubican en Infrastructure Layer. |

El flujo general es:

```text
Aplicación Web / Aplicación Móvil
              ↓
      REST API Controllers
              ↓
   Command / Query Handlers
              ↓
   Identity & Access Domain
              ↓
  Repository Implementations
              ↓
        MySQL Database
```

#### 4.2.1.4. Infrastructure Layer

La **Infrastructure Layer** proporciona las implementaciones técnicas necesarias para proteger, persistir y validar la identidad de los usuarios.

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| `TokenService` | JWT (JSON Web Token) | Genera y valida los tokens de acceso que el resto de los Bounded Contexts consumen para autorizar sus solicitudes. |
| `PasswordHasher` | Hashing seguro (Spring Security) | Protege la contraseña antes de persistirla; implementa el contrato `IPasswordHasher`. |
| `Authorization Middleware` | Spring Security Filter | Valida el token de acceso en cada solicitud protegida y aplica el control de acceso por rol. |
| `Repository Implementations` | Spring Boot / Spring Data JPA | Implementan las interfaces de repositorio del dominio. |
| `EntityManager` | Spring Data JPA | Gestiona el acceso de la aplicación a la base de datos. |
| `EdgeGatewayAuthorizationFilter` | Spring Security Filter | Se ejecuta antes del filtro JWT: si la cabecera `X-Edge-Key` corresponde a un Edge Gateway registrado, autentica la solicitud con `EdgeGatewayPrincipal` (identificador del gateway y de su galería). |
| MySQL | MySQL | Persiste cuentas de usuario, códigos de recuperación, intentos no autorizados y Edge Gateways. |
| Servicio de envío de código | Firebase Authentication | Envía por correo el código de 6 dígitos de recuperación de contraseña generado internamente por el backend. |

#### 4.2.1.5. Bounded Context Software Architecture Component Level Diagrams

Los siguientes diagramas muestran cómo se distribuyen los componentes del Bounded Context dentro de los contenedores de StorePulse.

##### Web Application

La aplicación web, desarrollada con Angular, contiene la interfaz de identidad y acceso y el servicio encargado de consumir los servicios REST correspondientes.

![StorePulse - Identity and Access Management - Web Components](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/identity-and-access-management/01-iam-web-component.puml&fmt=svg&v=5)

##### Mobile Application

La aplicación móvil, desarrollada con Flutter y Dart, contiene la interfaz de identidad y acceso y el servicio encargado de consumir la API REST.

![StorePulse - Identity and Access Management - Mobile Components](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/identity-and-access-management/02-iam-mobile-component.puml&fmt=svg&v=5)

##### REST API

La REST API, desarrollada con Spring Boot, concentra los controladores, manejadores de comandos y consultas, dominio, repositorios y los servicios de seguridad (`TokenService`, `PasswordHasher`) del contexto. El `EdgeGatewayAuthorizationFilter` autentica al Edge Gateway con su `X-Edge-Key` y el `ApplicationReadyEventHandler` lo registra al arrancar.

![StorePulse - Identity and Access Management - REST API Components](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/identity-and-access-management/03-iam-rest-api-component.puml&fmt=svg&v=6)

##### Edge API

La Edge API, desarrollada con Flask, autentica a los nodos ESP32 de dos formas. La principal, desde el Sprint 3, es la **clave común de nodos** de la galería (`EDGE_NODE_KEY`): `GalleryDeviceApplicationService` acepta al nodo si su `DEVICE_ID` está en el catálogo de la galería que descarga cada 30 segundos de la REST API (`GET /iot-devices/edge-catalog`) y responde `200`; si no lo está, lo guarda como nodo detectado, lo reporta a la REST API (`POST /detected-iot-devices`) con el tipo que envía el nodo y responde `403` hasta que el administrador lo registre en un stand desde la web. Una clave incorrecta recibe `401`. Ambas llamadas a la REST API usan la cabecera `X-Edge-Key` con `BACKEND_EDGE_KEY`, por lo que el Edge ya no necesita el token de un usuario. Se mantiene el registro individual de nodos con API key propia, guardada solo como verificador PBKDF2-SHA256, y la verificación local del token del administrador, por lo que funciona sin conexión a internet. El módulo de monitoreo usa `IamContextFacade` para validar al nodo antes de aceptar su telemetría.

![StorePulse - Identity and Access Management - Edge Components](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/identity-and-access-management/06-iam-edge-component.puml&fmt=svg&v=2)

##### Embedded Application

La aplicación embebida, desarrollada en C++ sobre ESP32 con Modest IoT, toma su identificador fijo (`DEVICE_ID`) y la clave común de nodos de la galería (`API_KEY`, igual a `EDGE_NODE_KEY`) de `Secrets.h`, que no se versiona. Al arrancar se conecta a la red y se autentica con `EdgeApiGatewayClient`, que envía también su tipo (`NODE_DEVICE_TYPE` de `Config.h`) para que la web muestre el nodo pendiente con su función, y la cabecera `X-API-Key` en cada petición a la Edge API. Mientras la Edge API responda `403`, el nodo queda a la espera de que el administrador lo registre.

![StorePulse - Identity and Access Management - Embedded Components](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/identity-and-access-management/07-iam-embedded-component.puml&fmt=svg&v=1)

#### 4.2.1.6. Bounded Context Software Architecture Code Level Diagrams

Los diagramas de nivel de código detallan la estructura interna del dominio y el modelo de persistencia asociado al contexto.

##### 4.2.1.6.1. Bounded Context Domain Layer Class Diagrams

El diagrama de clases presenta los agregados raíz `UserAccount`, `PasswordRecovery`, `UnauthorizedAccessAttempt` y `EdgeGateway`, sus objetos de valor, las enumeraciones de rol y estado, los repositorios y los eventos de dominio. Las relaciones muestran cómo cada agregado permanece independiente y se referencia únicamente por identificador (`UserId`), siguiendo el límite de consistencia transaccional recomendado entre agregados.

![StorePulse - Identity and Access Management - Domain Layer Class Diagram](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/identity-and-access-management/04-iam-domain-class.puml&fmt=svg&v=5)

###### Edge API

En la Edge API, el agregado `Device` representa a cada nodo ESP32 registrado. Controla el ciclo de vida de su credencial: autentica la API key mientras está activo, la rota y se revoca. `ApiCredential` guarda solo el verificador PBKDF2-SHA256 de la clave, y `AuthenticatedUser` representa al administrador identificado por el token de la REST API. Para la clave común de nodos, `GalleryDevice` representa un dispositivo IoT de la galería descargado del catálogo de la REST API y `DetectedNode` un nodo que presentó la clave pero aún espera al administrador; `GalleryDeviceClient` es el contrato de salida hacia la REST API.

![StorePulse - Identity and Access Management - Edge Domain Layer Class Diagram](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/identity-and-access-management/08-iam-edge-domain-class.puml&fmt=svg&v=2)

##### 4.2.1.6.2. Bounded Context Database Design Diagram

El modelo de datos representa la persistencia de los principales elementos del contexto.

| Tabla | Propósito | Relación principal |
|---|---|---|
| `users` | Almacenar las cuentas de usuario, su correo, contraseña protegida, rol y estado. | Un usuario puede tener múltiples códigos de recuperación e intentos no autorizados registrados. |
| `password_recovery_codes` | Almacenar los códigos de recuperación de contraseña generados, su vigencia y uso. | Cada código pertenece a un usuario. |
| `unauthorized_access_attempts` | Almacenar los intentos de acceso que no cumplieron con el rol requerido. | Cada intento puede estar asociado a un usuario autenticado. |
| `edge_gateways` | Almacenar los Edge Gateways, su galería y el hash único de su API key. | Cada gateway pertenece a una galería de Property Management (`gallery_id`). |

Las relaciones del modelo de datos son:

- `users` → `password_recovery_codes`
- `users` → `unauthorized_access_attempts`

![StorePulse - Identity and Access Management - Database Design](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/identity-and-access-management/05-iam-database.puml&fmt=svg&v=5)

###### Edge API

La Edge API guarda los nodos registrados en la tabla `devices` de su base SQLite local. `platform_device_id` vincula cada nodo con su dispositivo IoT de la REST API y `credential_verifier` guarda el verificador de la API key, nunca la clave. La tabla `gallery_devices` guarda el catálogo de la galería, que se reemplaza en cada sincronización, y `detected_nodes` los nodos que esperan al administrador; un nodo detectado se elimina cuando aparece en el catálogo.

![StorePulse - Identity and Access Management - Edge Database Design](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/identity-and-access-management/09-iam-edge-database.puml&fmt=svg&v=2)

