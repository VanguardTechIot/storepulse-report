# Conclusiones

## Conclusiones y Recomendaciones

### Conclusiones

StorePulse responde a una necesidad real del negocio: la gestión de galerías comerciales sigue dependiendo de inspecciones manuales, WhatsApp y prorrateos estimados, mientras que los administradores e inquilinos no cuentan con información verificable ni alertas automáticas. Las entrevistas de needfinding confirmaron este problema en ambos segmentos y las entrevistas de validación del Sprint 3 contrastaron la solución con usuarios reales de cada uno.

El control de acceso por rol es esencial para la adopción: los inquilinos aceptan la instalación del sistema solo si su información queda aislada y protegida, mientras el administrador obtiene la visión consolidada del inmueble. Esta decisión se mantuvo hasta la implementación: la Web Application queda reservada al Gallery Administrator, la Mobile Application atiende al administrador y al inquilino, y la REST API filtra cada consulta según la galería y el local del usuario.

El proyecto mantiene una trazabilidad sólida desde la evidencia hasta el producto. Las entrevistas sustentaron los arquetipos, las hipótesis y el Impact Mapping; estas decisiones se convirtieron en historias del backlog, luego en los Bounded Contexts del diseño táctico y finalmente en el código de cada producto, organizado por contexto con DDD y Clean Architecture tanto en la REST API como en la Web Application, la Mobile Application y la Edge API.

Al cierre del Sprint 3 la solución IoT funciona de extremo a extremo. Los cuatro nodos ESP32 (humo, intrusión, consumo y área común) envían su telemetría a la Edge API, que evalúa localmente las reglas de seguridad y sincroniza con la REST API desplegada en Railway; las alertas llegan al administrador por correo y en la Mobile Application, y al inquilino en la vista de su local. La arquitectura con Edge permite que los nodos sigan detectando intrusión y humo aunque se pierda la conexión a internet, y que los eventos se sincronicen con su fecha y hora originales al restablecerse.

La conexión de nodos nuevos sin registro manual resolvió dos problemas operativos detectados en el Sprint 2. El Edge se autentica con su propia clave en lugar del token de un usuario que vencía cada 24 horas, y un nodo desconocido se reporta como pendiente para que el administrador lo registre en un local desde la Web Application, sin cargar números de serie a mano ni reiniciar servicios.

Los tres sprints cumplieron sus objetivos con entregas incrementales y verificadas. El Sprint 1 publicó el Landing Page y la base de la Web Application; el Sprint 2 desplegó la REST API, la Web Application integrada, la primera versión de la Mobile Application y de la Edge API; y el Sprint 3 completó la Embedded Application, el cobro de planes con Stripe Checkout y las alertas de emergencia, con 16 de 17 tareas terminadas y las suites de pruebas en verde en cada repositorio.

El trabajo con GitFlow, Conventional Commits y releases versionados permitió integrar el aporte de los seis integrantes en siete repositorios sin perder estabilidad. Acordar primero los contratos compartidos (errores de la API, fachadas entre contextos, claves del Edge y de los nodos) antes de desarrollar en paralelo redujo los conflictos de integración que se presentaron en el Sprint 1.

### Recomendaciones

Completar el servicio de notificaciones. El envío de correos con Resend y las notificaciones push con Firebase Cloud Messaging quedaron en progreso al cierre del Sprint 3; al integrarlos, conviene actualizar la sección 4.2.10, los diagramas de Safety and Emergencies y la configuración de despliegue de la sección 6.1.

Validar los nodos con hardware real en una galería piloto. Las pruebas del Sprint 3 se hicieron con simulaciones en Wokwi y chips personalizados; una instalación piloto permitiría calibrar los umbrales del sensor MQ-2, la sensibilidad del PIR y la precisión del YF-S201 y del PZEM-004T en condiciones reales.

Preparar el Edge y los secretos para producción. El Edge debe ejecutarse en un dispositivo dedicado de la galería con un servidor WSGI en lugar del servidor de desarrollo de Flask, y las claves (Stripe, Edge, nodos y JWT) deben rotarse y administrarse desde un gestor de secretos al pasar de los entornos de prueba a producción.

Automatizar la integración continua. Ejecutar las suites de pruebas y el build de cada repositorio en cada pull request evitaría regresiones al integrar ramas, y permitiría detectar a tiempo problemas como un archivo de dependencias desincronizado.

Ampliar la cobertura de pruebas. La Mobile Application cuenta con pocas pruebas automatizadas frente a la REST API y la Web Application, y el firmware de los nodos se verifica principalmente mediante simulación; conviene agregar pruebas de los ViewModels móviles y pruebas unitarias de la lógica de los sensores.

Agregar actualizaciones remotas del firmware (OTA). Con nodos instalados en muchos locales, actualizar el firmware por cable no escala; las actualizaciones OTA desde el Edge reducirían el costo de mantenimiento y el tiempo de corrección de fallas.

## Video About-the-Team
El video presenta al equipo VanguardTech y su experiencia en el desarrollo de StorePulse.

<table>
  <tr><th style="text-align: center;">Video About-the-Team</th></tr>
  <tr><td align="center"><a href="https://shorturl.at/MBdUP"><img src="../../assets/videos/about-the-team.png" alt="Video About-the-Team" width="100%"/></a></td></tr>
  <tr><td align="center"><a href="https://shorturl.at/MBdUP">https://shorturl.at/MBdUP</a></td></tr>
</table>