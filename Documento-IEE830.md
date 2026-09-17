# 📄 Documento IEEE 830 - BienestarPlus

Para visualizar el documento visita [aquí](https://docs.google.com/document/d/1jO-JOv0SaXTIRHunbalfgW85wD6_NcRmnWqHcPrdbsw/edit?tab=t.0)

| Fecha | Revisión | Autor           | Verificado dep. Calidad. |
|-------|----------|-----------------|--------------------------|
| 2025  | 1.0.0    | ISPC Soluciones | Cristian Vellio          |


## 1. Introducción

Este documento constituye la Especificación de Requisitos de Software (ERS) para el sistema de información web **BienestarPlus**. Su estructura y contenido se han desarrollado siguiendo las directrices establecidas en la práctica recomendada por el estándar **IEEE 830-1998 (ANSI/IEEE 830-1998)**, complementadas con principios de metodologías ágiles, con el objetivo de garantizar requisitos adaptables, orientados al usuario y compatibles con la evolución iterativa del proyecto.

## 1.1 Propósito

Definir las especificaciones funcionales para el desarrollo de un sistema de información web orientado a la promoción de hábitos de vida saludables. La aplicación permitirá a los usuarios registrar, visualizar y dar seguimiento a sus actividades diarias relacionadas con el bienestar personal, fomentando la constancia mediante métricas de progreso semanales y mensuales, y ofreciendo un seguimiento personalizado a través de una interfaz intuitiva y motivadora.

## 1.2 Audiencia Objetivo

Esta especificación está dirigida a personas adultas jóvenes y adultas, de cualquier género, entre 25 y 50 años de edad, residentes en países hispanohablantes. El público objetivo estará interesado en monitorear y mejorar sus hábitos de salud y bienestar general, utilizando medios tecnológicos para acceder a los servicios de la aplicación.

## 1.3 Objetivo General

Desarrollar una aplicación web que permita a los usuarios registrar de manera sistemática sus hábitos diarios de alimentación, actividad física y sueño, con el fin de visualizar patrones de comportamiento y fomentar la toma de conciencia sobre su estilo de vida, contribuyendo así a su bienestar general.

## 1.4 Objetivos Específicos

- Brindar seguimiento visual del progreso semanal y mensual en hábitos clave como alimentación, sueño, actividad física e hidratación mediante indicadores gráficos.
- Implementar una checklist diaria que refleje los objetivos de bienestar alcanzados.
- Proporcionar recordatorios y notificaciones programadas para mantener el compromiso de los usuarios.

## 1.5 Alcance

Este documento describe el desarrollo de una aplicación web orientada al seguimiento de hábitos saludables. El alcance del proyecto Bienestar Plus contempla el desarrollo de una aplicación web dinámica full-stack orientada al seguimiento de hábitos saludables en jóvenes y adultos. El sistema estará compuesto por un frontend desarrollado en Angular (TypeScript) y un backend construido con Django (Python), garantizando una arquitectura robusta, escalable y segura.

### Funcionalidades Incluidas

* Registro e inicio de sesión mediante credenciales y autenticación OAuth con Google, utilizando sesiones gestionadas por Django.
* Gestión de perfiles de usuario y personalización de preferencias.
* Dashboard interactivo con métricas visuales del progreso del usuario.
* Registro y seguimiento de hábitos diarios (alimentación, sueño, hidratación, ejercicio).
* Edición y visualización del historial de hábitos.
* Alertas y recordatorios configurables.
* Interfaz adaptable y responsiva para múltiples dispositivos.
* Persistencia de datos mediante base de datos relacional.
* Seguridad en el manejo de datos personales (validaciones).
* Navegación fluida y experiencia de usuario optimizada (UX/UI).



### Funcionalidades Excluidas

* Integración con dispositivos externos (ej. wearables) no está contemplada en esta versión.
* Funcionalidades premium o de pago.
* Internacionalización (multilenguaje).
* Seguridad (encriptaciones).
* Ruta única y protegida (Angular Guard) para el Admin.
* Perfil Admin (CRUD Datos).
* Métricas de Progreso de Usuario y sus Estadísticas para saber su progreso semanal/mensual (#US:12).
* Manejo de Recursos Bienestar.
* Otros hábitos que no sean Ejercicio.

El producto final está orientado a brindar una solución accesible y efectiva que promueva la adopción de hábitos saludables, a través de una plataforma tecnológica moderna y amigable con el usuario.


## 1.6 Personal Involucrado

| Nombre                       | Rol              | Categoría Profesional  | Responsabilidad          | Información de Contacto                   |
|------------------------------|----------------- |------------------------|--------------------------|-------------------------------------------|
| Santiago Andres Roque Bustos | Developer        | Estudiante             | Desarrollo               | sbustos12345@gmail.com                    |
| Eric Victor Hugo Heredia     | Developer        | Estudiante             | Diseño/Desarrollo        | ericvheredia@gmail.com                    |
| Franco Rodrigo Miranda       | Developer        | Estudiante             | Desarrollo/QA Tester     | mirandafranco.ispc@gmail.com              |
| Nahir Nicolas Ñañez          | Developer        | Estudiante             | Diseño/Desarrollo        | nahir1009@gmail.com                       |
| Matías León Bordón Ríos      | Developer        | Estudiante             | Desarrollo               | matiasleon.br.2010@gmail.com              |
| Cristian Adrian Vellio       | Scrum Master     | Estudiante             | Desarrollo/Gestión       | velliocristian@gmail.com                  |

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

## 1.8 Referencias

- IEEE Computer Society. *IEEE Recommended Practice for Software Requirements Specifications*. IEEE Std 830-1998.

## 1.9 Resumen del Documento

Este documento especifica los requisitos del sistema **BienestarPlus**, orientado a fomentar hábitos saludables mediante el registro, seguimiento y visualización de actividades diarias.

- **Sección 1: Introducción**  
  Define el propósito, alcance, público objetivo y visión general del sistema.
- **Sección 2: Descripción General**  
  Describe la perspectiva del producto, características de los usuarios, restricciones, supuestos y dependencias.
- **Sección 3: Requisitos Específicos**  
  Detalla los requisitos funcionales y no funcionales, incluyendo el Product Backlog.

# 2. Descripción General

## 2.1 Perspectiva del Producto

**BienestarPlus** será una aplicación web autónoma accesible desde navegadores modernos, diseñada para el registro y seguimiento de hábitos diarios de salud. El sistema integra servicios externos cuando son necesarios para determinadas funcionalidades, como Google OAuth para la autenticación de usuarios. Su diseño será responsivo para adaptarse tanto a computadoras como a dispositivos móviles.

## 2.2 Características de los Usuarios

### Administrador

- **Formación:** Conocimientos básicos en herramientas informáticas.
- **Capacidades:** Control y gestión del sistema, mantenimiento de datos, actualización de contenido.
- **Actividades Principales:** Administración general del sistema y revisión de métricas de usuarios.

### Usuario Estándar

- **Formación:** Conocimientos básicos en el uso de entornos web.
- **Capacidades:** Registro, consulta y visualización de información sobre hábitos saludables.
- **Actividades Principales:** Carga de datos y seguimiento de su propio progreso.

## 2.3 Restricciones

* El sistema estará disponible únicamente como una aplicación web, por lo que requiere acceso a Internet para su uso. No se contempla el desarrollo de una versión de escritorio o móvil nativa en esta etapa.
* El diseño debe ser compatible con navegadores modernos (Chrome, Firefox, Edge) y con dispositivos móviles mediante diseño responsivo.
* El desarrollo del sistema se realizará utilizando tecnologías como HTML, CSS, JavaScript y frontend con Framework Angular; backend con Django Rest Framework.
* La autenticación y el acceso a funcionalidades protegidas deberán gestionarse mediante mecanismos seguros provistos por Django y los proveedores externos de autenticación autorizados.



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
* RF-37: El sistema debe permitir a los usuarios autenticarse mediante Google utilizando el protocolo OAuth. 


### Módulo de Gestión de Contenido y Bienestar

* RF-13: El sistema debe calcular el Índice de Masa Corporal (IMC) del usuario basado en los datos de PerfilSalud.
* RF-14: El sistema debe gestionar (CRUD) las entidades de Recursos de Bienestar.
* RF-15: El sistema debe permitir la subida y visualización de imágenes de perfil de usuario.
* RF-16: El sistema debe consumir una API externa para mostrar noticias relacionadas con bienestar y salud.
* RF- 17: El sistema debe permitir al usuario visualizar, editar y eliminar sus datos personales.
* RF-18: El sistema debe permitir al usuario exportar y descargar hábitos y estadísticas filtradas en formato CSV o Excel.

### Módulo de Registro de Hábitos

* RF-19: El sistema debe permitir al usuario configurar (CRUD) sus hábitos (ej. editar ejercicios).
* RF-20: El sistema debe permitir el registro de cumplimiento diario (SeguimientoHabito) y almacenar cada entrada con su fecha y valor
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
* RF-32: El sistema debe permitir al Administrador gestionar (CRUD) los recursos educativos (RecursoBienestar).
* RF-33: Exportación de métricas filtradas. El sistema debe permitir al usuario Administrador descargar las métricas y estadísticas del dashboard en un archivo local. 
* RF-34: El sistema debe permitir al administrador subir imágenes descriptivas para ejercicios.
* RF-35: El sistema debe permitir al administrador eliminar usuarios inactivos o que incumplan las políticas del sistema.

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

* RNF-15: La interfaz del registro de hábitos debe ser fácil de utilizar.
* RNF-16: El registro de hábitos debe completarse en pocos pasos para mejorar la experiencia de usuario.
* RFN - 17 El sistema debe mantener consistencia visual en formularios y botones del módulo.
* RFN - 18 La información registrada debe almacenarse en forma segura y persistente.
* RFN - 19 Los registros de hábitos deben sincronizarse correctamente con dashboard y métricas.

### Módulo de Notificaciones

* RNF-20: El sistema debe priorizar las notificaciones más recientes sin necesidad de navegación adicional.
* RNF-21: El sistema debe enviar notificaciones/alertas en tiempo real.
* RNF-22: El sistema debe mostrar una interfaz de notificaciones/alertas claras, intuitivas y fácilmente reconocibles. 

### Módulo de Administración

* RNF-23: El sistema debe proveer gráficos intuitivos y de fácil comprensión.
* RNF-24: El sistema debe solo  permitir la visualización del dashboard de Administrador al usuario con dicho rol.
* RNF-25: El sistema debe solicitar confirmación ante acciones críticas.
* RNF-26: El sistema debe reflejar los cambios en las métricas/estadísticas en tiempo real con la menor dilación.


## 3.1.1 Product Backlog

El siguiente listado presenta de forma resumida las Historias de Usuario vigentes del proyecto. Los criterios de aceptación, dependencias y escenarios detallados se encuentran definidos en el Product Backlog del proyecto.

| ID | Historia de Usuario | Prioridad | Estado |
|---|---|---|---|
| US01 | Como usuario, quiero poder ver al ingresar al sitio una landing page a la que volver como HOME del sitio. | ALTA | Completada |
| US02 | Como usuario, quiero poder ver una página informativa con la descripción del proyecto y el equipo de trabajo. | ALTA | Completada |
| US03 | Como usuario, quiero registrarme con mi correo electrónico y contraseña para poder crear una cuenta. | ALTA | Completada |
| US04 | Como usuario, quiero ver una navbar que me permita navegar por las diferentes secciones del sitio de manera cómoda. | ALTA | Completada |
| US05 | Como usuario, quiero ver un footer que contenga la información pertinente de la organización, como logo, contacto y redes sociales. | ALTA | Completada |
| US06 | Como usuario, quiero poder ver la página de inicio de sesión para acceder a mis datos registrados. | ALTA | Completada |
| US07 | Como usuario, al iniciar sesión quiero poder ver la página de mi perfil, que muestre mis datos y la sección mis hábitos, con acceso a la sección de mi tablero. | ALTA | Completada |
| US08 | Como usuario, quiero cargar, ver, editar y borrar mis hábitos diarios de alimentación, sueño, ejercicio e hidratación para llevar un seguimiento en mi perfil. | ALTA | Completada |
| US09 | Como usuario, quiero ver barras de progreso semanales/mensuales para motivarme a mejorar en Mi Tablero. | BAJA | Completada |
| US10 | Como usuario, quiero recibir una recomendación de enfoque de ejercicio basada en mi IMC al registrarme, para mantenerme comprometido y optimizar mi rutina inicial. | ALTA | Completada |
| US11 | Como usuario, quiero visualizar una checklist de los objetivos de bienestar completados. | BAJA | Completada |
| US12 | Como usuario, quiero ver un resumen general de mi rendimiento en el dashboard. | BAJA | Pendiente |
| US13 | Como administrador, quiero visualizar estadísticas generales del sistema en el dashboard. | BAJA | Completada |
| US14 | Como administrador, quiero almacenar datos de logs en una BD No Relacional de MongoDB. | ALTA | Pendiente |
| US15 | Como usuario, quiero cambiar mi imagen (foto) de perfil. | MEDIA | Completada |
| US16 | Como administrador, quiero poder cargar una imagen descriptiva a cada ejercicio. | MEDIA | Pendiente |
| US17 | Como usuario, quiero ver contenido de noticias pertinente en la Landing Page mediante una API externa. | BAJA | Completada |
| US18 | Como usuario, quiero poder crear y modificar un Plan Nutricional. | ALTA | Pendiente |
| US19 | Como usuario, quiero poder recibir recursos de material de apoyo y bienestar psicológico. | ALTA | Pendiente |
| US20 | Como usuario, quiero recibir un correo para recuperar mi contraseña en caso de olvidarla para poder volver a acceder a mi cuenta. | ALTA | Pendiente |
| US21 | Como usuario, quiero disponer de un checkbox en mis hábitos nutricionales. | MEDIA | Completada |
| US22 | Como usuario, quiero disponer de un checkbox en mis hábitos de hidratación para constatar mi ingesta de agua. | BAJA | Pendiente |
| US23 | Como usuario, quiero disponer de un checkbox en mis hábitos psicológicos para constatar mis horas de sueño. | BAJA | Pendiente |
| US24 | Como usuario, quiero recibir notificaciones a modo de recordatorios/alerta de nuevo contenido agregado, como nuevos ejercicios y actualizaciones. | ALTA | Completada |
| US25 | Como administrador, quiero visualizar estadísticas y métricas generales de los logs de inicio de sesión de los usuarios. | ALTA | Pendiente |
| US26 | Como usuario, quiero ver, editar y borrar mis datos personales para mantener actualizado mi perfil. | ALTA | Completada |
| US27 | Como usuario, quiero visualizar calorías de mis comidas diarias para mejorar mis hábitos nutricionales. | MEDIA | Pendiente |
| US28 | Como usuario, quiero recibir una alerta/notificación para recordar completar los checkbox de hábitos nutricionales cuando no los haya completado. | BAJA | Pendiente |
| US29 | Como administrador, quiero poder eliminar usuarios si pasan más de 365 días inactivos o suben contenido inapropiado. | ALTA | Pendiente |
| US30 | Como usuario, quiero poder cambiar a modo nocturno para mejorar mi experiencia de usuario. | BAJA | Pendiente |
| US31 | Como administrador, quiero poder exportar y descargar las métricas y estadísticas del sistema en formato CSV o Excel para realizar análisis externos del comportamiento de los usuarios. | MEDIA | Pendiente |
| US32 | Como usuario, quiero poder exportar y descargar mis hábitos y estadísticas en formato CSV o Excel para poder analizar mi progreso fuera de la aplicación. | MEDIA | Pendiente |
| US33 | Como usuario, quiero que mis hábitos registrados permanezcan almacenados en el sistema para poder visualizar y continuar mi seguimiento diario en cualquier momento. | ALTA | Completada |
| US34 | Como usuario, quiero recibir un correo de bienvenida con información inicial y recomendaciones para comenzar a utilizar correctamente la plataforma. | MEDIA | Pendiente |
| US35 | Como usuario, quiero poder iniciar sesión utilizando un proveedor externo mediante OAuth, como Google, para acceder a mi cuenta de BienestarPlus de forma segura y sencilla. | ALTA | Completada |
| US36 | Como administrador, quiero poder buscar y filtrar la lista de usuarios por nombre/email, mes y año de registro, y rol, para poder ubicar rápidamente a un usuario específico o un grupo de usuarios. | MEDIA | Completada |