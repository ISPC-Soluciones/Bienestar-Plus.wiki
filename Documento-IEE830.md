# 📄 Documento IEEE 830 - BienestarPlus

Para visualizar el documento visita [aquí](https://docs.google.com/document/d/1jO-JOv0SaXTIRHunbalfgW85wD6_NcRmnWqHcPrdbsw/edit?tab=t.0)

| Fecha | Revisión | Autor           | Verificado dep. Calidad. |
|-------|----------|-----------------|--------------------------|
| 2025  | 1.0.0    | ISPC Soluciones | Cristian Vellio          |
| 2026  | 2.0.0    | ISPC Soluciones | Cristian Vellio          |


## 1. Introducción

Este documento constituye la Especificación de Requisitos de Software (ERS) para el sistema de información web BienestarPlus. Su estructura y contenido se han desarrollado siguiendo las directrices establecidas en la práctica recomendada por el estándar IEEE 830-1998 (ANSI/IEEE 830-1998), complementadas con principios de metodologías ágiles, con el objetivo de garantizar requisitos adaptables, orientados al usuario y compatibles con la evolución iterativa del proyecto.

## 1.1 Propósito

El propósito de este documento es definir las especificaciones funcionales para el desarrollo de un sistema de información web orientado a la promoción de hábitos de vida saludables. La aplicación permitirá a los usuarios registrar, visualizar y dar seguimiento a sus actividades diarias relacionadas con el bienestar personal. A través de una plataforma intuitiva y centrada en el usuario, se busca fomentar la constancia mediante métricas de progreso semanales y mensuales, así como seguimiento personalizado. El sistema está diseñado para facilitar el cambio positivo mediante una interfaz amigable y motivadora.

## 1.2 Audiencia Objetivo

Esta especificación de requisitos está dirigida a personas adultas jóvenes y adultas, de cualquier género, comprendidas en el rango etario de 25 a 50 años. El público objetivo se encuentra en países hispanohablantes, ya que la aplicación será desarrollada en español latinoamericano. Está orientada a usuarios interesados en monitorear y mejorar sus hábitos de salud y bienestar general, mediante el seguimiento de comportamientos cotidianos. Se espera que los usuarios dispongan de los medios tecnológicos necesarios para acceder y utilizar los servicios que la aplicación proporciona.

## 1.3 Objetivo General

Desarrollar una aplicación web que permita a los usuarios registrar de manera sistemática sus hábitos diarios relacionados con la alimentación, la actividad física y el sueño, con el fin de visualizar patrones de comportamiento y fomentar la toma de conciencia sobre su estilo de vida actual, contribuyendo así a la mejora progresiva de su bienestar general.

## 1.4 Objetivos Específicos

- Monitoreo y Análisis Dinámico: Proveer un Dashboard interactivo que permita el seguimiento visual del progreso semanal y mensual en hábitos de salud, utilizando indicadores gráficos avanzados y cálculo automático de métricas clave como el IMC. 
- Gestión Integral y Personalizada: Facilitar la autogestión de hábitos (ejercicio, nutrición, hidratación, sueño) mediante CRUDs intuitivos, permitiendo al usuario configurar metas y visualizar su cumplimiento diario a través de interfaces de checklist. 
- Comunicación en Tiempo Real y Compromiso: Implementar un sistema de notificaciones proactivo mediante WebSockets y alertas automáticas, para fomentar la adherencia al tratamiento y mantener al usuario motivado. 
- Administración Centralizada y Control: Dotar a los administradores de herramientas para la gestión dinámica del catálogo de ejercicios y recursos educativos, así como el control de usuarios y la generación de reportes de métricas para análisis externo. 
- Soberanía de Datos y Portabilidad: Garantizar que el usuario mantenga el control sobre su información, permitiendo la exportación de sus estadísticas e historiales en formatos estándar (CSV/Excel). 


## 1.5 Alcance

Este documento describe el desarrollo de Bienestar Plus, una aplicación web full-stack diseñada para la optimización y el seguimiento de hábitos saludables. El proyecto abarca desde la concepción hasta la implementación técnica, contemplando las siguientes dimensiones:

- Arquitectura: Desarrollo de una aplicación dinámica basada en una arquitectura Client-Server. El Frontend está construido con Angular 20+, utilizando componentes standalone y una navegación protegida por AuthGuards. El Backend se desarrolla bajo Django REST Framework (DRF), asegurando una API RESTful robusta y segura.
- Persistencia de Datos (Arquitectura Híbrida): Implementación de una base de datos relacional (PostgreSQL) para datos transaccionales, perfiles de usuario y gestión de hábitos; y una base de datos no relacional (MongoDB) para el almacenamiento de logs de actividad, auditoría de seguridad y eventos del sistema.
- Seguridad: Implementación de OAuth para la autenticación externa mediante Google, utilizando sesiones seguras gestionadas por Django, cifrado de credenciales y validación estricta de permisos por roles (RBAC). 
- Funcionalidades Transversales: Integración de APIs de terceros para enriquecimiento de contenido, sistema de correos transaccionales para bienvenida y recuperación de cuentas, y notificaciones bidireccionales mediante Django Channels (WebSockets).
- Infraestructura: Despliegue optimizado mediante Docker y Docker Compose, garantizando un entorno de desarrollo, pruebas y ejecución local replicable y consistente.


### Funcionalidades Incluidas

* Autenticación y Seguridad: Registro e inicio de sesión mediante credenciales y autenticación OAuth con Google, utilizando sesiones gestionadas por Django. Almacenamiento seguro de contraseñas y uso estricto de HTTPS. 
* Gestión de Usuarios y Roles: Control de acceso basado en roles (RBAC) con Rutas Protegidas (Angular Guards) para diferenciar el acceso al Dashboard de Administrador y al de Usuario.
* Gestión de Perfil: Alta, edición y eliminación de datos personales, carga de imágenes de perfil y personalización de preferencias (Modo claro/oscuro). 
* Gestión de Bienestar y Hábitos: Registro, edición y eliminación (CRUD) de hábitos de ejercicio, planes nutricionales, hidratación y sueño mediante componentes interactivos (checkboxes).
* Métricas y Dashboard: Visualización interactiva de estadísticas de progreso (semanal/mensual) y cálculo dinámico de IMC. 
* Gestión de Contenido (Admin): CRUD completo para Ejercicios (con carga de imágenes), Recursos de Bienestar y catálogo educativo. 
* Notificaciones y Tiempo Real: Sistema de recordatorios automáticos y alertas de nuevo contenido mediante WebSockets (Django Channels). 
* Persistencia Híbrida: Almacenamiento relacional (PostgreSQL/MySQL) para datos transaccionales y No Relacional (MongoDB) para logs de auditoría y actividad del sistema. 
* Utilidades y Exportación: Módulo de exportación de datos a CSV/Excel (tanto para usuarios como para administradores). 
* UX/UI: Interfaz responsive, navegación fluida (Angular 20+) y cumplimiento de normas de accesibilidad básicas. 
* Integraciones: Consumo de APIs externas para noticias de salud y servicios transaccionales de correo (SMTP). 
* recursos:Grilla dinámica que presenta cada recurso en formato de tarjeta (card), mostrando su categoría, descripción detallada y un botón de acceso rápido. . 




### Funcionalidades Excluidas

* Dispositivos Externos: No se contempla la integración con wearables (smartwatches, bandas de fitness, etc.). 
* Modelo de Negocio: No se incluyen funcionalidades premium, pasarelas de pago o niveles de suscripción. 
* Internacionalización: El sistema operará únicamente en el idioma definido originalmente (sin soporte multi-lenguaje). 
* Escalabilidad masiva: No se contempla el despliegue en microservicios complejos ni el manejo de millones de usuarios concurrentes en esta versión (MVP). 
* IA Generativa: Aunque existen recomendaciones, no se incluye motor de Inteligencia Artificial propio para la creación de planes de entrenamiento personalizados (se limita a lógica de negocio estándar). 
* Social: No se incluyen redes sociales integradas, foros de discusión entre usuarios o chat privado (el enfoque es personal/auto-gestión). 


El producto final está orientado a brindar una solución accesible y efectiva que promueva la adopción de hábitos de ejercicio saludables, a través de una plataforma tecnológica moderna y amigable con el usuario.


## 1.6 Personal Involucrado

| Nombre                       | Rol              | Categoría Profesional  | Responsabilidad          | Información de Contacto                   |
|------------------------------|----------------- |------------------------|--------------------------|-------------------------------------------|
| Santiago Andres Roque Bustos | Developer        | Estudiante             | Desarrollo               | sbustos12345@gmail.com                    |
| Eric Victor Hugo Heredia     | Developer        | Estudiante             | Diseño/Desarrollo        | ericvheredia@gmail.com                    |
| Franco Rodrigo Miranda       | Developer        | Estudiante             | Desarrollo/QA Tester     | mirandafranco.ispc@gmail.com              |
| Nahir Nicolas Ñañez          | Developer        | Estudiante             | Diseño/Desarrollo        | nahir1009@gmail.com                       |
| Cristian Adrian Vellio       | Scrum Master / Developer    | Estudiante             | Desarrollo/Gestión       | velliocristian@gmail.com                  |

## 1.7 Definiciones, Acrónimos y Abreviaturas

| Nombre        | Descripción                                                                          |
|---------------|--------------------------------------------------------------------------------------|
| Usuario       | Persona que usará el sistema para gestionar procesos.                                |
| Administrador | Superusuario encargado de gestionar el sistema.                                      |
| SIS-I         | Sistema de Información Web para la Gestión de Procesos Administrativos y Académicos. |
| ERS           | Especificación de Requisitos de Software.                                            |
| RF            | Requerimiento Funcional.                                                             |
| RNF           | Requerimiento No Funcional.                                                          |
| US            | Historia de Usuario.                                                                 |
| TES           | Historia de Habilitación Técnica.                                                               |

## 1.8 Referencias

| Título del Documento | Referencia |
|---------------|--------------------------------------------------------------------------------------|
| IEEE Computer Society. IEEE Recommended Practice for Software Requirements Specifications. | IEEE Std 830-1998 |

## 1.9 Resumen del Documento

Este documento especifica los requisitos del sistema **BienestarPlus**, orientado a fomentar hábitos saludables mediante el registro, seguimiento y visualización de actividades diarias.

- **Sección 1: Introducción**: Define el propósito del sistema, los objetivos específicos del proyecto y el alcance técnico integral.
- **Sección 2: Descripción General**: Detalla la perspectiva del producto, el perfil de los usuarios, las restricciones de infraestructura y las dependencias tecnológicas.
- **Sección 3: Requisitos Específicos**: Consolida los requerimientos funcionales y no funcionales, junto con el Product Backlog priorizado que guía el ciclo de desarrollo ágil.

# 2. Descripción General

## 2.1 Perspectiva del Producto

Bienestar Plus es una aplicación web dinámica, desarrollada bajo un esquema full-stack moderno, concebida como una solución integral para el seguimiento de la salud y el bienestar. A diferencia de las herramientas convencionales de registro, el sistema integra una arquitectura robusta que combina persistencia relacional (PostgreSQL) y no relacional (MongoDB) para garantizar tanto la integridad de los datos transaccionales como la auditabilidad de la actividad del usuario.

El producto está diseñado para ser:

* Accesible: Totalmente basado en web, sin requerir instalaciones locales, optimizado para navegadores modernos y dispositivos de cualquier factor de forma mediante un diseño responsive.
* Interoperable: Capaz de extender sus capacidades funcionales mediante la integración con servicios de terceros (noticias de bienestar, autenticación OAuth), proporcionando una experiencia conectada.
* Seguro y Escalable: Construido utilizando mecanismos de autenticación mediante sesiones gestionadas por Django, OAuth, HTTPS y control de acceso basado en roles (RBAC), diseñado para escalar según las necesidades de gestión de hábitos de los usuarios y el control administrativo centralizado. 
* Evolutivo: Gracias a su arquitectura modular basada en Angular (Componentes Standalone) y Django REST Framework, el sistema permite una evolución continua y un despliegue simplificado mediante entornos contenerizados (Docker).


## 2.2 Características de los Usuarios

| Tipo de Usuario | Administrador|
|---------------|--------------------------------------------------------------------------------------|
| Formación | Posee conocimientos básicos en el manejo de herramientas informáticas.|
| Capacidades | Puede realizar acciones de control y gestión del sistema, como mantenimiento, supervisión de datos, y actualización de contenido.|
| Actividades Principales | Administración general del sistema, revisión de métricas de usuarios y control de funcionamiento.|

| Tipo de Usuario | Estándar |
|---------------|--------------------------------------------------------------------------------------|
| Formación | Cuenta con conocimientos básicos del uso de entornos web.|
| Capacidades | Interactúa con la aplicación para registrar, consultar y visualizar información relacionada con sus hábitos saludables.|
| Actividades Principales | Carga de datos, revisión de sus estadísticas personales, y seguimiento del progreso individual.|

## 2.3 Restricciones

* Plataforma y Conectividad: El sistema se despliega exclusivamente como una aplicación web, requiriendo una conexión a Internet activa para su funcionamiento y acceso a servicios externos (APIs, correos electrónicos). No se contempla el desarrollo de aplicaciones nativas (móviles o escritorio) en esta fase.
* Compatibilidad: El front-end debe garantizar una experiencia consistente en navegadores web modernos (Google Chrome, Mozilla Firefox, Microsoft Edge) y mantener una visualización óptima en dispositivos móviles, tablets y escritorio mediante diseño responsivo.
* Stack Tecnológico Obligatorio: El desarrollo debe ceñirse estrictamente al stack definido: Angular 20+ (con componentes standalone y TypeScript) para el frontend, y Django REST Framework para el backend. No se permite el uso de otros frameworks web para el núcleo de la aplicación.
* Infraestructura de Despliegue: La ejecución local y el entorno de desarrollo deben estar garantizados mediante Docker y Docker Compose. El sistema debe ser capaz de levantarse mediante un comando único, manteniendo la integridad entre los servicios de BD relacional (PostgreSQL), BD no relacional (MongoDB) y el entorno de ejecución del backend.
* Políticas de Seguridad: Es imperativo el uso de HTTPS para toda comunicación entre cliente y servidor. Se prohíbe el almacenamiento de credenciales en texto plano y se deberán gestionar de forma segura las sesiones de autenticación y las credenciales asociadas a proveedores OAuth. 
* Dependencias de Terceros: La integración con APIs externas (Google, APIs de salud, etc.) está sujeta a la disponibilidad y políticas de uso de los proveedores. El sistema debe manejar de forma elegante la interrupción temporal o fallos en estos servicios externos sin comprometer la operatividad de los módulos core.
* Cumplimiento de Estándares: Todo desarrollo debe alinearse con las convenciones definidas en la Definition of Done (DoD), incluyendo la obligatoriedad de pasar la peer review y las pruebas de integración antes de cualquier despliegue a la rama principal.




# 3. Requisitos Específicos

## 3.1 Requerimientos Funcionales

### Módulo de Visualización de Interfaz

* RF-01: El sistema debe mostrar la siguiente sección: landing Page (HOME).
* RF-02: El sistema debe mostrar la sección: Perfil de Usuario Estándar (Gestión de Perfil y Rutina). 
* RF-03: El sistema debe mostrar la sección: Dashboard de Usuario (Visualización de gráficos, estadísticas y progreso).
* RF-04: El sistema debe mostrar la siguiente sección: Quienes Somos.
* RF-05: El sistema debe mostrar barra de progreso diaria, sobre la rutina de ejercicios (Hábito Ejercicios).
* RF-06: El sistema debe mostrar la siguiente sección: Página de Inicio de Sesión y Registro.
* RF-07: El sistema debe permitir cambiar entre modo claro y modo nocturno.


### Módulo de Autenticación

* RF-08: El sistema debe permitir el registro de nuevos usuarios mediante un formulario de alta.
* RF-09: El sistema debe permitir el inicio de sesión de usuarios Estándar y Administradores mediante credenciales.
* RF-10: El sistema debe validar las credenciales ingresadas y notificar en caso de error.
* RF-11: El sistema debe permitir la recuperación de contraseña mediante envío automático de correo electrónico.
* RF-12: El sistema debe enviar automáticamente un correo de bienvenida luego del registro exitoso de un usuario.
* RF-37: El sistema debe permitir a los usuarios autenticarse mediante Google utilizando el protocolo OAuth. Cuando el correo electrónico validado por el proveedor corresponda a un usuario existente, el sistema deberá asociar la autenticación con dicho usuario sin generar registros duplicados. Cuando el correo no corresponda a un usuario existente, el sistema deberá crear un nuevo usuario y permitirle completar posteriormente los datos requeridos de su perfil. 



### Módulo de Gestión de Contenido y Bienestar

* RF-13: El sistema debe calcular el Índice de Masa Corporal (IMC) del usuario basado en los datos de ```PerfilSalud```.
* RF-14: El sistema debe gestionar (CRUD) las entidades de Recursos de Bienestar.
* RF-15: El sistema debe permitir la subida y visualización de imágenes de perfil de usuario.
* RF-16: El sistema debe consumir una API externa para mostrar noticias relacionadas con bienestar y salud.
* RF- 17: El sistema debe permitir al usuario visualizar, editar y eliminar sus datos personales.
* RF-18: El sistema debe permitir al usuario exportar y descargar hábitos y estadísticas filtradas en formato CSV o Excel.


### Módulo de Registro de Hábitos

* RF-19: El sistema debe permitir al usuario configurar (CRUD) sus hábitos (ej. editar ejercicios).
* RF-20: El sistema debe permitir el registro de cumplimiento diario (```SeguimientoHabito```) y almacenar cada entrada con su fecha y valor
* RF-21: El sistema debe almacenar persistentemente los hábitos y registros del usuario para mantener historial y estadísticas.
* RF-22: El sistema debe permitir al usuario crear, visualizar, editar y eliminar planes nutricionales.
* RF-23: El sistema debe permitir registrar hábitos nutricionales mediante checkboxes diarios.
* RF-24: El sistema debe permitir registrar ingesta de agua mediante checkboxes diarios.
* RF-25: El sistema debe permitir registrar horas de sueño mediante checkboxes diarios.
* RF-26: El sistema debe mostrar un resumen general del rendimiento y progreso del usuario en el dashboard.


### Módulo de Notificaciones

* RF-27: El sistema debe enviar recomendaciones al usuario.
* RF-28:  El sistema debe permitir visualizar las notificaciones desde el perfil del usuario.
* RF-29: El sistema debe enviar recordatorios automáticos al usuario para completar hábitos pendientes.


### Módulo de Administración

* RF-30: El sistema debe proveer una interfaz de Dashboard de Administrador.
* RF-31: El sistema debe permitir al Administrador realizar operaciones CRUD sobre el catálogo de Ejercicios..
* RF-32: El sistema debe permitir al Administrador gestionar (CRUD) los recursos educativos (```RecursoBienestar```).
* RF-33: Exportación de métricas filtradas. El sistema debe permitir al usuario Administrador descargar las métricas y estadísticas del dashboard en un archivo local. 
* RF-34: El sistema debe permitir al administrador subir imágenes descriptivas para ejercicios.
* RF-35: El sistema debe permitir al administrador eliminar usuarios inactivos o que incumplan las políticas del sistema.
* RF- 36: El sistema debe permitir buscar a los usuarios a través de la implementación de filtros.


## 3.2 Requerimientos No Funcionales

### Módulo de Visualización de Interfaz

* RNF-01: El sistema debe mostrar una interfaz intuitiva y fácil de navegar.
* RNF-02: El sistema debe mostrar una interfaz responsive que se adapte a cualquier pantalla. 
* RNF-03: El sistema debe mostrar una interfaz cuyo aspecto sea consistente en aspecto en enteridad de la aplicación.
* RNF-04: El sistema debe cumplir criterios básicos de accesibilidad (contraste de colores, fuentes, tamaños).
* RNF-05: El sistema debe mostrar mensajes visuales estandarizados para las acciones correctas/permitidas o incorrectas/no permitidas.
* RNF-06: El sistema debe mantener tiempos de carga reducidos entre pantallas.
* RNF-07: El sistema debe mantener compatibilidad entre navegadores.


### Módulo de Autenticación

* RNF-08: El sistema debe contener formularios que validen datos en tiempo real y muestran mensajes claros de error.
* RNF-09: El sistema debe gestionar la autenticación de usuarios mediante sesiones seguras administradas por Django, incluyendo la integración con proveedores externos de autenticación OAuth autorizados. 
* RNF-10: El sistema debe almacenar las contraseñas de los usuarios cifradas utilizando mecanismos seguros de encriptación.
* RNF-11: El sistema debe permitir la comunicación entre cliente y servidor mediante https.
* RNF-12: El sistema debe manejar control de acceso basado en roles y permisos.


### Módulo de Gestión de Contenido y Bienestar

* RNF-13: El sistema debe compartir con los usuarios contenido que tenga solo un impacto psicológico positivo (motivacional).
* RNF-14: El cálculo del IMC y la actualización de la interfaz gráfica deben realizarse en un tiempo menor a 500 milisegundos tras la confirmación de los datos de peso y altura por parte del usuario. 


### Módulo de Registro de Hábitos

* RNF-15: La interfaz del registro de hábitos debe ser fácil de utilizar
* RNF-16: El registro de hábitos debe completarse en pocos pasos para mejorar la experiencia de usuario
* RFN - 17 El sistema debe mantener consistencia visual en formularios y botones del módulo
* RFN - 18 La información registrada debe almacenarse en forma segura y persistente
* RFN - 19 Los registros de hábitos deben sincronizarse correctamente con dashboard y métricas


### Módulo de Notificaciones

* RNF-20: El sistema debe priorizar las notificaciones más recientes sin necesidad de navegación adicional.
* RNF-21: El sistema debe enviar notificaciones/alertas en tiempo real.
* RNF-22: El sistema debe mostrar una interfaz de notificaciones/alertas claras, intuitivas y fácilmente reconocibles. 


### Módulo de Administración

* RNF-23: El sistema debe proveer gráficos intuitivos y de fácil comprensión.
* RNF-24: El sistema debe solo  permitir la visualización del dashboard de Administrador al usuario con dicho rol.
* RNF-25: El sistema debe solicitar confirmación ante acciones críticas.
* RNF-26: El sistema debe reflejar los cambios en las métricas/estadísticas en tiempo real con la menor dilación.

### Módulo de Infraestructura y Despliegue
* RNF-27: El sistema debe estar contenerizado mediante Docker, garantizando un entorno de ejecución estandarizado e idéntico tanto para el desarrollo local como para producción (gracias a la orquestación con Docker Compose). 
* RNF-28: El sistema debe desplegarse en la nube utilizando Vercel como plataforma de alojamiento tanto para el servicio de Frontend como para el Backend.
* RNF-29: La infraestructura del sistema debe asegurar una comunicación persistente, segura y fluida entre el Frontend, el Backend y la base de datos PostgreSQL alojada en Supabase.
* RNF-30: El sistema debe garantizar que las comunicaciones en los entornos desplegados utilicen protocolos seguros (HTTPS y variables de entorno protegidas para las credenciales de conexión).


## 3.1.1 Product Backlog
Para ver el Product Backlog completo con las US con sus Criterios de Aceptación, los Sprints Backlogs, y Matriz de Trazabilidad dirigirse a la sección [🧩 Product Backlog, Sprints Backlogs y Matriz de Trazabilidad](https://github.com/ISPC-Soluciones/Bienestar-Plus/wiki/Historias-de-Usuario) 

