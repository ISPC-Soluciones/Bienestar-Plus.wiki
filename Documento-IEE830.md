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

* Registro e inicio de sesión con autenticación segura (JWT).
* Gestión de perfiles de usuario y personalización de preferencias.
* Dashboard interactivo con métricas visuales del progreso del usuario.
* Registro y seguimiento de hábitos diarios (alimentación, sueño, hidratación, ejercicio).
* Edición y visualización del historial de hábitos.
* Alertas y recordatorios configurables.
* Interfaz adaptable y responsiva para múltiples dispositivos.
* Persistencia de datos mediante base de datos relacional.
* Seguridad en el manejo de datos personales (encriptación, validaciones).
* Navegación fluida y experiencia de usuario optimizada (UX/UI).



### Funcionalidades Excluidas

* Integración con dispositivos externos (ej. wearables) no está contemplada en esta versión.
* Funcionalidades premium o de pago.
* Internacionalización (multilenguaje).
* Seguridad.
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

**BienestarPlus** será una aplicación web autónoma accesible desde navegadores modernos, diseñada para el registro y seguimiento de hábitos diarios de salud. No requerirá instalaciones locales ni dependerá de integraciones externas. Su diseño será responsivo para adaptarse tanto a computadoras como a dispositivos móviles.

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

- La aplicación será exclusivamente web y requerirá conexión a Internet.
- Compatible con navegadores modernos (Chrome, Firefox, Edge).
- Se utilizarán tecnologías como HTML, CSS, JavaScript, y posiblemente Angular.
- No se incluirán bases de datos, autenticación segura ni cálculos en tiempo real en esta versión inicial.

# 3. Requisitos Específicos

## 3.1 Requerimientos Funcionales

### Módulo de Visualización de Interfaz

- **RF-01:** El sistema debe mostrar la siguiente sección: landing Page (HOME).
- **RF-02:** El sistema debe mostrar la siguiente sección: Perfil de Usuario Estándar (Visualización únicamente de Funcionalidades CRUD). 
- **RF-03:** El sistema debe mostrar la siguiente sección: Dashboard dentro del Perfil de Usuario Estándar (Visualización únicamente, gráficos y estadísticas).
- **RF-04:** El sistema debe mostrar la siguiente sección: Quienes Somos.
- **RF-05:** El sistema debe mostrar barras de progreso semanales y mensuales de cada hábito.

### Módulo de Autenticación

- **RF-06:** Permitir el registro de nuevos usuarios mediante formulario.
- **RF-07:** Permitir inicio de sesión de usuarios registrados.
- **RF-08:** Validar credenciales e informar errores de inicio de sesión.

### Módulo de Registro de Hábitos

- **RF-09:** Permitir el registro diario de alimentación, sueño, ejercicio e hidratación.
- **RF-10:** Almacenar cada registro con fecha y hora.

### Módulo de Notificaciones

- **RF-11:** Enviar recordatorios diarios para completar registros.
- **RF-12:** Permitir al usuario activar o desactivar notificaciones.

## 3.1.1 Product Backlog

| ID   | Historia de Usuario                                                                                                             | Prioridad | Estado    |
|------|----------------------------------------------------------------------------------------------------------------------------------|-----------|-----------|
| US01 | Como usuario, quiero poder ver al llegar al ingresar al sitio una landing page a la que volver como HOME del sitio.                             | ALTA      | Completada |
| US02 | Como usuario, quiero poder ver una página informativa con la descripción del proyecto y el equipo de trabajo.                                                        | ALTA      | Completada |
| US03 | Como usuario, quiero registrarme con mi correo electrónico y contraseña para poder crear una cuenta.      | ALTA      | Completada |
| US04 | Como usuario, quiero ver una navbar que me permita navegar por las diferentes secciones del sitio de manera cómoda.                                         | ALTA     | Completada |
| US05 | Como usuario, quiero ver un footer que contenga la información pertinente de la organización, como logo, ubicación, contacto, redes sociales.                                        | ALTA     | Completada |
| US06 | Como usuario, quiero iniciar sesión para acceder a mis datos registrados.                             | BAJA     | Completada |
| US07 | Como usuario, al iniciar sesión quiero poder ver la página de mi perfil, que muestre mis datos y la sección mis hábitos, con acceso a la sección de mi Tablero.                                                   | ALTA      | Completada |
| US08 | Como usuario, quiero cargar, ver, editar, borrar, mis hábitos diarios de alimentación, sueño, ejercicio e hidratación para llevar un seguimiento en mi perfil.                                                 | ALTA      | Completada |
 | US09 | Como usuario, quiero ver barras de progreso semanales/mensuales para motivarme a mejorar en mi Tablero.                                                 | BAJA      | Completada |
| US10 | Como usuario, quiero recibir recordatorios diarios para no olvidar completar mis hábitos.                                                 | BAJA      | Pendiente |
| US11 | Como usuario, quiero ver una checklist diaria del progreso de mis objetivos de bienestar completados.                                                 | BAJA      | Pendiente |
| US12 | Como usuario, quiero ver un resumen general de mi rendimiento en el dashboard.                                                 | BAJA      | Completada |
| US13 | Como administrador, quiero visualizar estadísticas generales de uso del sistema                                                 | BAJA | Pendiente |