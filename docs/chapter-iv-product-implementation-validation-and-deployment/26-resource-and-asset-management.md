## 4.2.2. Bounded Context: Resource and Asset Management

El **Bounded Context de Resource and Asset Management** se encarga de administrar los recursos, activos y dispositivos IoT que forman parte de la solución StorePulse. Su responsabilidad principal es mantener la información necesaria para identificar, organizar, asignar y controlar el estado de los elementos físicos y lógicos gestionados por la plataforma. Desde el Sprint 3 también recibe los **nodos detectados** por el Edge Gateway: el administrador los ve como pendientes en la Web Application y los registra en un stand o los rechaza, sin registro manual de nodos.

Este contexto delimita las responsabilidades relacionadas con la administración de recursos y activos. Las operaciones de recepción de telemetría, registro de mediciones, evaluación de umbrales y generación de alertas pertenecen al **Bounded Context de Service Execution and Monitoring**, evitando mezclar responsabilidades entre ambos contextos.

### 4.2.2.1. Domain Layer

La **Domain Layer** contiene el núcleo de las reglas de negocio del contexto. En el modelo representado se identifican agregados raíz, entidades, objetos de valor, enumeraciones, interfaces de repositorio y eventos de dominio.

#### Aggregates, Entities and Value Objects

| Nombre | Categoría | Propósito y reglas de negocio |
|---|---|---|
| `Resource` | Aggregate Root | Representa un recurso administrado por StorePulse. Mantiene su nombre, descripción, ubicación y estado, y permite activarlo, desactivarlo, actualizar su información y asociarle activos. |
| `Asset` | Aggregate Root | Representa un activo administrado dentro de un recurso. Mantiene su tipo, estado y referencia al recurso al que pertenece. |
| `IoTDevice` | Entity | Representa un dispositivo IoT asociado a un activo. Mantiene número de serie, fabricante, versión de firmware y estado. |
| `Sensor` | Entity | Representa un sensor asociado a un dispositivo IoT. Su tipo y unidad permiten identificar la variable que participa en la infraestructura IoT. |
| `Meter` | Entity | Representa un medidor asociado a un dispositivo IoT, incluyendo su tipo y unidad de medición. |
| `DetectedIoTDevice` | Aggregate Root | Representa un nodo que el Edge Gateway de la galería detectó y que aún no es un dispositivo IoT. Mantiene su número de serie (en mayúsculas), el tipo que reporta el nodo, la galería, su estado de detección y la última detección. |
| `ResourceId` | Value Object | Encapsula el identificador de un recurso. |
| `AssetId` | Value Object | Encapsula el identificador de un activo. |
| `DeviceId` | Value Object | Encapsula el identificador de un dispositivo IoT. |
| `Location` | Value Object | Representa la ubicación de un recurso mediante dirección, piso y referencia. |

#### Enumeraciones del dominio

| Enumeración | Valores representados | Propósito |
|---|---|---|
| `ResourceStatus` | `ACTIVE`, `INACTIVE`, `MAINTENANCE` | Controla el estado operativo de un recurso. |
| `AssetType` | `IOT_DEVICE` | Clasifica el tipo de activo administrado. |
| `AssetStatus` | `ACTIVE`, `INACTIVE`, `MAINTENANCE` | Controla el estado del activo. |
| `SensorType` | `HUMIDITY`, `TEMPERATURE`, `WATER`, `ELECTRICITY` | Identifica el tipo de variable asociada a un sensor. |
| `MeterType` | `WATER`, `ELECTRICITY` | Identifica el tipo de medición asociada a un medidor. |
| `IoTDeviceType` | `INTRUSION_NODE`, `CAMERA_NODE`, `SMOKE_NODE`, `CONSUMPTION_NODE`, `COMMON_AREA_NODE` | Identifica la función de un nodo; el nodo lo reporta al autenticarse o el administrador lo elige al registrarlo. |
| `DetectionStatus` | `PENDING`, `REGISTERED`, `REJECTED` | Representa la decisión del administrador sobre un nodo detectado. |

#### Reglas y operaciones principales

| Elemento | Operaciones principales |
|---|---|
| `Resource` | Activar, desactivar, actualizar información y asignar activos. |
| `Asset` | Activar, desactivar, cambiar estado y asignarse a un recurso. |
| `IoTDevice` | Activar, desactivar y actualizar la versión de firmware. |
| `Sensor` | Activar y desactivar el sensor. |
| `Meter` | Activar y desactivar el medidor. |
| `DetectedIoTDevice` | Registrarse como pendiente la primera vez que el Edge lo reporta (si el número de serie ya es un dispositivo IoT, se ignora); volver a detectarse actualizando el tipo y la fecha, y regresar a pendiente si su dispositivo fue quitado; registrarse en un recurso (stand) creando el `IoTDevice` con el tipo reportado o el elegido por el administrador; rechazarse. Solo un nodo pendiente puede registrarse o rechazarse, y un nodo de otra galería se responde como no encontrado. |
| `IoTDevice` (quitar) | El administrador puede quitar un dispositivo de su galería; si el nodo sigue encendido, el Edge lo vuelve a reportar como pendiente, lo que permite repetir la demostración del registro. |

#### Repository Abstractions

| Interfaz | Responsabilidad |
|---|---|
| `IResourceRepository` | Guardar, buscar por identificador y recuperar recursos. |
| `IAssetRepository` | Guardar, buscar por identificador y recuperar activos asociados a un recurso. |
| `IIoTDeviceRepository` | Guardar y recuperar dispositivos IoT. |
| `IDetectedIoTDeviceRepository` | Guardar un nodo detectado, buscarlo por número de serie y listar los pendientes de una galería, del más reciente al más antiguo. |

#### Domain Events

| Evento | Origen | Propósito |
|---|---|---|
| `ResourceRegisteredEvent` | `Resource` | Representa el registro de un nuevo recurso. |
| `AssetRegisteredEvent` | `Asset` | Representa el registro de un nuevo activo. |
| `AssetAssignedToResourceEvent` | `Asset` | Representa la asignación de un activo a un recurso. |
| `IoTDeviceRegisteredEvent` | `IoTDevice` | Representa el registro de un dispositivo IoT. |


### 4.2.2.2. Interface Layer

La **Interface Layer** expone los puntos de entrada mediante los cuales las aplicaciones interactúan con este Bounded Context. En StorePulse, la comunicación se realiza mediante la **REST API**, utilizando HTTPS y JSON.

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| `ResourceController` | Spring Boot | Expone las operaciones relacionadas con recursos. |
| `AssetController` | Spring Boot | Expone las operaciones relacionadas con activos. |
| `IoTDevicesController` | Spring Boot | Expone las operaciones relacionadas con dispositivos IoT, incluida la eliminación de un dispositivo (`DELETE /iot-devices/{id}`) y el catálogo de la galería para el Edge Gateway (`GET /iot-devices/edge-catalog`, con `X-Edge-Key`). |
| `DetectedIoTDevicesController` | Spring Boot | Recibe los nodos que reporta el Edge (`POST /detected-iot-devices`, `202` si queda pendiente y `204` si ya está registrado) y permite al administrador listar los pendientes (`GET`), registrarlos en un recurso (`POST /{id}/registration`) y rechazarlos (`POST /{id}/rejection`). |
| Resource & Asset Management UI | Angular | Permite al administrador interactuar con la gestión de recursos, activos y dispositivos. En la vista de dispositivos, la tarjeta de nodos pendientes muestra cada nodo detectado con su número de serie, tipo y última detección, y permite registrarlo en un stand (reutilizando el diálogo de registro), rechazarlo o quitar un dispositivo registrado, con confirmación. |
| Resource & Asset UI | Flutter / Dart | Permite consultar información de recursos y activos desde la aplicación móvil. El registro de nodos queda solo en la web: la aplicación móvil es de observación. |

La interfaz no concentra las reglas de negocio. Su función es recibir las solicitudes externas y dirigirlas hacia los componentes de aplicación correspondientes.

### 4.2.2.3. Application Layer

La **Application Layer** coordina los casos de uso del contexto y actúa como intermediaria entre los controladores y el modelo de dominio.

| Componente | Responsabilidad |
|---|---|
| `Command Handlers` | Coordinar operaciones que modifican el estado de recursos, activos y dispositivos IoT. |
| `Query Handlers` | Procesar consultas relacionadas con recursos, activos y dispositivos IoT. |
| `Resource & Asset Domain` | Ejecutar las reglas y operaciones definidas en el dominio. |
| `Repository Implementations` | Persistir los cambios mediante las abstracciones de repositorio. |

El flujo general es:

```text
Aplicación Web / Aplicación Móvil
              ↓
      REST API Controllers
              ↓
   Command / Query Handlers
              ↓
    Resource & Asset Domain
              ↓
  Repository Implementations
              ↓
        MySQL Database
```

### 4.2.2.4. Infrastructure Layer

La **Infrastructure Layer** proporciona las implementaciones técnicas necesarias para persistir la información y comunicarse con la infraestructura IoT.

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| `Repository Implementations` | Spring Boot / Spring Data JPA | Implementar las interfaces de repositorio del dominio. |
| `EntityManager` | Spring Data JPA | Gestionar el acceso de la aplicación a la base de datos. |
| MySQL | MySQL | Persistir recursos, activos, dispositivos IoT y nodos detectados. |

Este contexto mantiene en la REST API el catálogo de dispositivos IoT (`IoTDevice`) y los nodos detectados (`DetectedIoTDevice`). En el Edge no tiene un módulo propio: la autenticación de los nodos, la descarga del catálogo de la galería y el reporte de los nodos detectados pertenecen a Identity and Access Management (sección 4.2.1), que vincula cada nodo con su `IoTDevice` mediante su identificador en la plataforma.

### 4.2.2.5. Bounded Context Software Architecture Component Level Diagrams

Los siguientes diagramas muestran cómo se distribuyen los componentes del Bounded Context dentro de los contenedores de StorePulse.

#### Web Application

La aplicación web, desarrollada con Angular, contiene una interfaz de gestión y un servicio encargado de consumir los servicios REST correspondientes. La tarjeta de nodos pendientes y el diálogo de registro trabajan sobre `ResourceAssetStore`, que mantiene los dispositivos y los nodos detectados con signals.

![StorePulse - Resource and Asset Management - Web Components](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/resource-asset-management/01-resource-asset-web-component.puml&fmt=svg&v=6)
#### Mobile Application

La aplicación móvil, desarrollada con Flutter y Dart, contiene la interfaz de recursos y activos y el servicio encargado de consumir la API REST.

![StorePulse - Resource and Asset Management - Mobile Components](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/resource-asset-management/02-resource-asset-mobile-component.puml&fmt=svg&v=5)

#### REST API

La REST API, desarrollada con Spring Boot, concentra los controladores, manejadores de comandos y consultas, dominio y repositorios del contexto. El Edge Gateway lee el catálogo y reporta los nodos detectados con su `X-Edge-Key`; la Web Application registra o rechaza los pendientes con el token del administrador.

![StorePulse - Resource and Asset Management - REST API Components](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/resource-asset-management/03-resource-asset-rest-api-component.puml&fmt=svg&v=6)
#### Edge API

En el Edge, la autenticación de los nodos, la sincronización del catálogo y el reporte de nodos detectados pertenecen a Identity and Access Management (sección 4.2.1.5). Cada nodo se vincula con su `IoTDevice` de este contexto mediante su identificador en la plataforma, que también acompaña a la telemetría sincronizada.
### 4.2.2.6. Bounded Context Software Architecture Code Level Diagrams

Los diagramas de nivel de código detallan la estructura interna del dominio y el modelo de persistencia asociado al contexto.

#### 4.2.2.6.1. Bounded Context Domain Layer Class Diagrams

El diagrama de clases presenta los agregados raíz `Resource`, `Asset` y `DetectedIoTDevice`, las entidades `IoTDevice`, `Sensor` y `Meter`, los objetos de valor, las enumeraciones, los repositorios y los eventos de dominio. Las relaciones muestran cómo un recurso administra activos y cómo los activos y dispositivos se organizan dentro del modelo.

![StorePulse - Resource and Asset Management - Domain Layer Class Diagram](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/resource-asset-management/05-resource-asset-domain-class.puml&fmt=svg&v=5)
#### 4.2.2.6.2. Bounded Context Database Design Diagram

El modelo de datos representa la persistencia de los principales elementos del contexto.

| Tabla | Propósito | Relación principal |
|---|---|---|
| `resources` | Almacenar información de los recursos. | Un recurso puede contener múltiples activos. |
| `assets` | Almacenar información de los activos. | Cada activo pertenece a un recurso y puede representar un dispositivo IoT. |
| `iot_devices` | Almacenar información de los dispositivos IoT. | Un dispositivo está asociado a un activo y puede contener sensores y medidores. |
| `sensors` | Almacenar sensores asociados a dispositivos. | Cada sensor pertenece a un dispositivo IoT. |
| `meters` | Almacenar medidores asociados a dispositivos. | Cada medidor pertenece a un dispositivo IoT. |
| `detected_iot_devices` | Almacenar los nodos reportados por el Edge Gateway, su tipo, galería, estado y última detección. | Al registrarse, su número de serie pasa a una fila de `iot_devices`. |

Las relaciones del modelo de datos son:

- `resources` → `assets`
- `assets` → `iot_devices`
- `iot_devices` → `sensors`
- `iot_devices` → `meters`

![StorePulse - Resource and Asset Management - Database Design](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/resource-asset-management/06-resource-asset-database.puml&fmt=svg&v=5)
