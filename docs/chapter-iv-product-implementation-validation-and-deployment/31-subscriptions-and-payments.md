# 4.2.7. Bounded Context: Subscriptions and Payments

El **Bounded Context de Subscriptions and Payments** concentra la contratación y el ciclo de vida de las suscripciones de las galerías comerciales, junto con el procesamiento de los pagos que las sustentan. Administra el catálogo de planes escalonados por cantidad de locales monitoreados, la activación y renovación de la suscripción, su cancelación y su expiración.

Este contexto es la puerta de entrada comercial de la solución: el Gallery Administrator es el único actor que contrata y asume el costo del servicio, mientras que el Tenant es el beneficiario sin participación en la decisión de compra. El procesamiento del cobro se delega a una **pasarela de pagos** externa, que confirma o rechaza la transacción. Desde el Sprint 3 esa pasarela es **Stripe Checkout** (modo de prueba): la REST API crea la sesión de pago, el administrador ingresa su tarjeta en la página alojada por Stripe y, al volver a StorePulse, la REST API confirma el pago consultando la sesión. StorePulse nunca recibe ni guarda los datos completos de la tarjeta; solo conserva la marca y los últimos cuatro dígitos para el historial. La gestión de los dispositivos como activo físico pertenece a **Resource and Asset Management**, que consume el evento de activación para habilitar el registro de dispositivos hasta el límite del plan contratado.

## 4.2.7.1. Domain Layer

La **Domain Layer** contiene el núcleo de las reglas de negocio del contexto. Se identifican tres agregados raíz, sus objetos de valor, enumeraciones, interfaces de repositorio y eventos de dominio.

### Aggregates, Entities and Value Objects

| Nombre | Categoría | Propósito y reglas de negocio |
|---|---|---|
| `SubscriptionPlan` | Aggregate Root | Representa un plan de suscripción publicado en el catálogo. Define el límite de locales monitoreados y el precio del periodo. Garantiza que el nombre sea único entre los planes activos y que un plan con suscripciones vigentes no pueda eliminarse. |
| `Subscription` | Aggregate Root | Representa la suscripción de una galería comercial. Controla su ciclo de vida completo (`PendingPayment`, `Active`, `Cancelled`, `Expired`) y el conteo de locales monitoreados frente al límite del plan. Garantiza que una galería no tenga dos suscripciones activas de forma simultánea y que la contratación se realice por inmueble completo. |
| `Payment` | Aggregate Root | Representa un cobro asociado a una suscripción. Registra el monto, el medio de pago y el resultado devuelto por la pasarela externa. Es inmutable tras su resolución. |
| `SubscriptionPlanId` | Value Object | Encapsula el identificador de un plan de suscripción. |
| `SubscriptionId` | Value Object | Encapsula el identificador de una suscripción. |
| `PaymentId` | Value Object | Encapsula el identificador de un pago. |
| `GalleryId` | Value Object | Referencia externa a la galería comercial, proveniente de Resource and Asset Management. |
| `GalleryAdministratorId` | Value Object | Referencia externa al administrador que contrata, proveniente de Identity and Access Management. |
| `PlanName` | Value Object | Nombre comercial del plan. Valida longitud y unicidad entre los planes activos. |
| `MonitoredUnitLimit` | Value Object | Cantidad máxima de locales que el plan permite monitorear. Valida que sea mayor que cero. |
| `Money` | Value Object | Encapsula el monto y la moneda de un precio o de un cobro. Valida que el monto no sea negativo. |
| `BillingPeriod` | Value Object | Encapsula la fecha de inicio y la fecha de vencimiento de un periodo de suscripción. |
| `GatewayReference` | Value Object | Encapsula el identificador de la transacción devuelto por la pasarela de pagos (el `PaymentIntent` de Stripe); evita registrar dos veces el mismo pago. |
| `CheckoutSession` | Value Object | Representa la sesión de Stripe Checkout creada para un pago: su identificador y la URL de la página de pago. |
| `PaymentCard` | Value Object | Representa la tarjeta que Stripe devuelve tras el pago, solo con su marca y sus últimos cuatro dígitos. |

### Enumeraciones del dominio

| Enumeración | Valores representados | Propósito |
|---|---|---|
| `SubscriptionStatus` | `PENDING_PAYMENT`, `ACTIVE`, `CANCELLED`, `EXPIRED` | Identifica el estado del ciclo de vida de una suscripción. |
| `PaymentStatus` | `PENDING`, `ACCEPTED`, `REJECTED` | Identifica el resultado del cobro devuelto por la pasarela externa. |
| `PaymentMethod` | `CREDIT_CARD`, `DEBIT_CARD`, `BANK_TRANSFER` | Identifica el medio de pago utilizado en la transacción. |
| `BillingCycle` | `MONTHLY`, `ANNUAL` | Identifica la periodicidad de cobro del plan contratado. |

### Commands

| Command | Actor u origen | Propósito |
|---|---|---|
| `PublishSubscriptionPlanCommand` | Platform Operator | Publicar un plan en el catálogo con su límite de locales y su precio. |
| `StartCheckoutCommand` | Gallery Administrator | Solicitar la contratación de un plan para su galería: crea la suscripción en pago pendiente si no existe y abre la sesión de Stripe Checkout con el precio del ciclo elegido y las URL de retorno. Reemplaza a la solicitud con datos de tarjeta del Sprint 2. |
| `ConfirmCheckoutCommand` | Gallery Administrator | Confirmar la sesión de Stripe al volver a StorePulse: si está pagada, registra el pago aceptado y activa la suscripción; si no, la rechaza. |
| `SeedSubscriptionCommand` | Datos de demostración | Activar una suscripción inicial para la galería de demostración sin pasar por Stripe. |
| `RenewSubscriptionCommand` | Gallery Administrator | Extender la vigencia de la suscripción por un periodo adicional. |
| `CancelSubscriptionCommand` | Gallery Administrator | Cancelar la suscripción vigente de su galería. |

### Reglas y operaciones principales

| Elemento | Operaciones principales |
|---|---|
| `SubscriptionPlan` | Publicarse en el catálogo validando la unicidad del nombre y que el límite de locales y el precio sean mayores que cero; impedir su eliminación mientras existan suscripciones activas asociadas. |
| `Subscription` | Crearse en estado de pago pendiente al solicitarse; activarse únicamente cuando la pasarela confirma el cobro; renovarse solo si el número de locales en uso no excede el límite del nuevo plan; cancelarse conservando la vigencia hasta el fin del periodo pagado; expirar automáticamente al alcanzarse la fecha de vencimiento, conservando acceso de solo lectura al histórico durante treinta días. |
| `Payment` | Registrarse cuando Stripe confirma la sesión de pago, con su referencia, marca y últimos cuatro dígitos de la tarjeta (un mismo `PaymentIntent` no se registra dos veces); resolverse con el resultado devuelto por la pasarela externa; disparar la activación de la suscripción cuando el cobro es aceptado; notificar al administrador y marcar la suscripción en riesgo cuando es rechazado. |

### Repository Abstractions

| Interfaz | Responsabilidad |
|---|---|
| `ISubscriptionPlanRepository` | Guardar un plan y recuperar el catálogo de planes publicados; verificar la unicidad del nombre. |
| `ISubscriptionRepository` | Guardar una suscripción y recuperarla por su identificador o por el de la galería; verificar la existencia de una suscripción activa. |
| `IPaymentRepository` | Guardar un pago y recuperar el histórico de cobros de una suscripción. |

### Domain Events

| Evento | Origen | Propósito |
|---|---|---|
| `SubscriptionPlanPublishedEvent` | `SubscriptionPlan` | Representa la publicación de un nuevo plan en el catálogo. |
| `SubscriptionRequestedEvent` | `Subscription` | Representa la solicitud de contratación de un plan por parte de una galería. |
| `PaymentRegisteredEvent` | `Payment` | Representa el cobro aceptado por la pasarela de pagos; dispara la activación de la suscripción. |
| `PaymentFailedEvent` | `Payment` | Representa el cobro rechazado por la pasarela; dispara la notificación al administrador. |
| `SubscriptionActivatedEvent` | `Subscription` | Representa la activación de la suscripción; Resource and Asset Management lo consume para habilitar el registro de dispositivos. |
| `MonitoredUnitLimitReachedEvent` | `Subscription` | Representa que la galería alcanzó el límite de locales monitoreados de su plan. |
| `SubscriptionRenewedEvent` | `Subscription` | Representa la extensión de la vigencia por un periodo adicional. |
| `SubscriptionCancelledEvent` | `Subscription` | Representa la cancelación solicitada por el administrador. |
| `SubscriptionExpiredEvent` | `Subscription` | Representa el vencimiento de la suscripción; los contextos operativos lo consumen para restringir el acceso a modo de solo lectura. |

## 4.2.7.2. Interface Layer

La **Interface Layer** expone las capacidades del contexto hacia la Web Application y la Mobile Application mediante la **REST API**, utilizando HTTPS y JSON. La confirmación del pago no llega por un webhook: la aplicación la solicita al volver de Stripe con el identificador de la sesión, y la REST API consulta a Stripe su estado.

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| `SubscriptionPlansController` | Spring Boot | Expone la publicación y la consulta del catálogo de planes. |
| `SubscriptionsController` | Spring Boot | Expone la consulta de la suscripción de una galería, el inicio del pago con Stripe Checkout (`POST /subscriptions/checkout-sessions`), su confirmación (`POST /subscriptions/checkout-sessions/{sessionId}/confirmation`), la cancelación y reactivación de la renovación automática y el histórico de pagos (`GET /subscriptions/{id}/payments`). |
| `ISubscriptionsFacade` | Spring Boot | Anti-Corruption Layer que expone a otros contextos el estado de la suscripción de una galería y su límite de locales monitoreados. |
| Subscriptions UI | Angular | Permite al Gallery Administrator consultar los planes, contratar, renovar y cancelar la suscripción de su galería. Al pagar redirige a Stripe Checkout, y la vista `checkout-complete` recibe el `session_id` al volver y confirma el pago. |
| Subscriptions UI | Flutter / Dart | Permite al Gallery Administrator consultar el estado y la vigencia de su suscripción y pagar el plan con Stripe Checkout, que se abre en el navegador del celular (`url_launcher`). |

## 4.2.7.3. Application Layer

La **Application Layer** coordina los comandos emitidos por los actores, resuelve las consultas de los read models y confirma con Stripe la sesión de pago y reacciona al vencimiento de las suscripciones.

| Componente | Responsabilidad |
|---|---|
| `Command Handlers` | Orquestar la publicación de planes, el inicio y la confirmación del checkout de Stripe, la renovación y la cancelación. |
| `Query Handlers` | Resolver las consultas de Plan Catalog, Available Plans, Payment Summary, Subscription Status y Payment History. |
| `Event Handlers` | Activar la suscripción al confirmarse el cobro, notificar al administrador y marcarla en riesgo al rechazarse, publicar la habilitación de dispositivos tras la activación, y verificar el límite de locales cuando Resource and Asset Management solicita registrar uno nuevo. |
| `Subscription Expiration Scheduler` | Tarea programada que detecta las suscripciones cuya fecha de vencimiento se ha alcanzado y emite el evento de expiración. |
| `Subscriptions and Payments Domain` | Ejecutar las reglas y operaciones definidas en el dominio. |
| `Repository Implementations` | Persistir los cambios mediante las abstracciones de repositorio. |

El flujo general es:

```text
Platform Operator / Gallery Administrator         Stripe Checkout
                    ↓                                      ↑
           REST API Controllers  ──── checkout ────→  StripePaymentGateway
                    ↓                                      ↓
             Command Handlers  ←──── confirmación ──  Sesión pagada
                    ↓
  Subscriptions and Payments Domain  ←──  Expiration Scheduler / Event Handlers
                    ↓
        Repository Implementations
                    ↓
              MySQL Database
                    ↓
              Query Handlers
                    ↓
            REST API Controllers
                    ↓
      Aplicación Web / Aplicación Móvil
```

## 4.2.7.4. Infrastructure Layer

La **Infrastructure Layer** proporciona las implementaciones técnicas necesarias para persistir la información y comunicarse con la pasarela de pagos y con los demás Bounded Contexts.

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| `Repository Implementations` | Spring Boot / Spring Data JPA | Implementan las interfaces de repositorio del dominio. |
| `EntityManager` | Spring Data JPA | Gestiona el acceso de la aplicación a la base de datos. |
| MySQL | MySQL | Persiste planes, suscripciones y pagos. |
| `StripePaymentGateway` | stripe-java (HTTPS/JSON) | Implementa el contrato `PaymentGateway`: crea la sesión de Stripe Checkout con el monto, la moneda y los metadatos de la suscripción, y recupera su estado de pago, la referencia del `PaymentIntent` y la tarjeta. Usa la clave secreta de `STRIPE_SECRET_KEY`; si Stripe no responde, devuelve el error `GATEWAY_UNAVAILABLE`. |
| `SubscriptionExpirationJob` | Hosted Service | Ejecuta periódicamente la verificación de suscripciones vencidas. |
| Evento saliente hacia Resource and Asset Management | Integration Event | Publica `SubscriptionActivatedEvent` para habilitar el registro de dispositivos hasta el límite del plan. |
| Evento saliente hacia los contextos operativos | Integration Event | Publica `SubscriptionExpiredEvent` para restringir el acceso a modo de solo lectura. |

## 4.2.7.5. Bounded Context Software Architecture Component Level Diagrams

Los diagramas de componentes de este Bounded Context se elaboran con **Structurizr DSL** (`assets/architecture/subscriptions-and-payments/subscriptions-and-payments.dsl`), siguiendo la misma herramienta utilizada en los demás contextos. El archivo `.dsl` es el código fuente; las imágenes siguientes son la exportación de cada vista.

### Web Application

La aplicación web, desarrollada con Angular, contiene la interfaz de contratación y gestión de la suscripción, junto con el servicio encargado de consumir los servicios REST correspondientes. El pago se completa en la página de Stripe Checkout, que devuelve al administrador a la vista de confirmación.

![StorePulse - Subscriptions and Payments - Web Components](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/subscriptions-and-payments/01_Subscriptions_Web_Component.puml&fmt=svg&v=3)

### Mobile Application

La aplicación móvil, desarrollada con Flutter y Dart, contiene la interfaz de consulta del estado y la vigencia de la suscripción, junto con el servicio encargado de consumir la API REST.

![StorePulse - Subscriptions and Payments - Mobile Components](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/subscriptions-and-payments/02_Subscriptions_Mobile_Component.puml&fmt=svg&v=2)

### REST API

La REST API, desarrollada con Spring Boot, concentra los controladores, los manejadores de comandos, consultas y eventos, el dominio, los repositorios, la fachada ACL y `StripePaymentGateway`, el adaptador hacia Stripe.

![StorePulse - Subscriptions and Payments - REST API Components](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/subscriptions-and-payments/03_Subscriptions_REST_API_Component.puml&fmt=svg&v=3)

## 4.2.7.6. Bounded Context Software Architecture Code Level Diagrams

Los diagramas de nivel de código se elaboran con **PlantUML**.

### 4.2.7.6.1. Bounded Context Domain Layer Class Diagrams

El diagrama de clases presenta los agregados raíz `SubscriptionPlan`, `Subscription` y `Payment`, sus objetos de valor (entre ellos `CheckoutSession`, la sesión de Stripe Checkout, y `PaymentCard`, con la marca y los últimos cuatro dígitos de la tarjeta), las enumeraciones del contexto, los repositorios, los eventos de dominio y la interfaz de Anti-Corruption Layer. `Subscription` referencia al plan contratado mediante su identificador, y `Payment` referencia a la suscripción que sustenta, sin compartir referencias directas entre sus entidades internas.

![StorePulse - Subscriptions and Payments - Domain Layer Class Diagram](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/subscriptions-and-payments/04-subscriptions-domain-class.puml&fmt=svg&v=3)

### 4.2.7.6.2. Bounded Context Database Design Diagram

El modelo de datos representa la persistencia de los principales elementos del contexto.

| Tabla | Propósito | Relación principal |
|---|---|---|
| `subscription_plans` | Almacenar el catálogo de planes publicados con su límite de locales y su precio. | Independiente; referenciada por `subscriptions`. |
| `subscriptions` | Almacenar la suscripción de cada galería con su estado, vigencia y locales monitoreados. | `gallery_id` es una referencia externa a Resource and Asset Management, sin FK física entre contextos. |
| `payments` | Almacenar los cobros asociados a cada suscripción y su resultado. | Relación uno a muchos con `subscriptions` mediante FK física. |

![StorePulse - Subscriptions and Payments - Database Design](https://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/VanguardTechIot/storepulse-report/refs/heads/develop/assets/architecture/subscriptions-and-payments/05-subscriptions-database.puml&fmt=svg&v=2)
