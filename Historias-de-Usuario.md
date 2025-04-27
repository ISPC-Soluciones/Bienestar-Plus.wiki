# 📋 Historias de Usuario y Criterios de Aceptación

Para visualizar el documento visita [aquí](https://docs.google.com/spreadsheets/d/1TpnUzdSN9ahVm-3kN5u4k39vle1eRuLk/edit?gid=1014978083#gid=1014978083)

| ID | Rol | Característica / Funcionalidad | Razón / Resultado | Escenario | Criterio de Aceptación | Contexto | Evento | Resultado / Comportamiento Esperado | Prioridad | Dependencia |
|----|-----|-------------------------------|-------------------|-----------|------------------------|----------|--------|-------------------------------------|-----------|-------------|
| US01 | Usuario | Registrarse con correo y contraseña | Crear una cuenta nueva | 1 | Formulario de registro | Usuario desea crear una cuenta | Presiona "Registrarse" | Se muestra formulario con: nombre, apellido, mail, contraseña | ALTA | - |
|     |        |                               |                   | 2 | Registro exitoso | Usuario completa datos válidos | Presiona "Confirmación" | Se confirma la creación de cuenta con alerta o mensaje | - | - |
|     |        |                               |                   | 3 | Verificar formato de mail y contraseña | Usuario ingresa datos inválidos | Presiona "Confirmación" | Se muestra error y ejemplo de formato correcto | - | - |
|     |        |                               |                   | 4 | Mail ya registrado | Usuario ingresa mail existente | Presiona "Confirmación" | Se muestra error indicando que el mail ya está en uso | - | - |
|     |        |                               |                   | 5 | Validar campos incompletos | Usuario deja campos vacíos | Presiona "Confirmación" | Se indica que faltan campos por completar | - | - |
| US02 | Usuario | Iniciar sesión | Acceder a datos registrados | 1 | Formulario inicio de sesión | Usuario desea iniciar sesión | - | Se muestra formulario de mail y contraseña | ALTA | - |
|     |        |                               |                   | 2 | Inicio de sesión exitoso | Usuario ingresa datos válidos | Presiona "Iniciar Sesión" | Redirige al dashboard | - | - |
|     |        |                               |                   | 3 | Verificar formato de mail y contraseña | Datos inválidos | Presiona "Iniciar Sesión" | Error de validación con ejemplo de formato correcto | - | - |
|     |        |                               |                   | 4 | Validar campos incompletos | Campos vacíos | Presiona "Iniciar Sesión" | Indica que faltan campos por completar | - | - |
|     |        |                               |                   | 5 | Vínculo a formulario de registro | Usuario no registrado | Al intentar loguearse | Se muestra link al formulario de registro | - | - |
| US03 | Usuario | Cargar hábitos diarios | Seguimiento de hábitos | 1 | Acceso a sección de registro | Usuario accede al dashboard | Navega a sección de hábitos | Se muestran campos de alimentación, sueño, ejercicio e hidratación | ALTA | - |
|     |        |                               |                   | 2 | Registro exitoso de hábitos | Usuario ingresa datos diarios | Guarda datos | Se guarda registro con fecha y hora y se confirma | - | - |
|     |        |                               |                   | 3 | Visualización de registros anteriores | Usuario consulta historial | Navega en historial | Se muestran registros anteriores por fecha | - | - |
| US04 | Usuario | Ver barras de progreso | Visualizar evolución | 1 | Visualización de gráficos | Usuario accede al dashboard | Visualiza el dashboard | Se muestran gráficos de progreso semanal/mensual | ALTA | - |
|     |        |                               |                   | 2 | Actualización dinámica | Usuario registra nuevos datos | Guarda datos | Gráficos se actualizan automáticamente | - | - |
| US05 | Usuario | Recibir recordatorios diarios | Mantener constancia | 1 | Mostrar recordatorio | Usuario inicia sesión o accede a página | Carga perfil personal | Se muestra recordatorio de hábitos pendientes | MEDIA | - |
|     |        |                               |                   | 2 | Recordatorio según hábito | Registro de hábito incompleto | Guarda hábito | Se muestra alerta de cantidad faltante para alcanzar la meta diaria | - | - |
|     |        |                               |                   | 3 | Mensaje de motivación | Cumplimiento de metas | Hábitos registrados completos | Se muestra felicitación por cumplimiento | - | - |
| US06 | Usuario | Visualizar checklist de hábitos completados | Seguimiento sencillo | 1 | Visualizar checklist | Usuario accede a página de hábitos | Ingreso a página | Se muestra checklist de hábitos diarios | ALTA | - |
|     |        |                               |                   | 2 | Marcar hábito como completado | Cumplimiento de hábito | Registro completo | Se actualiza checklist como completado | - | - |
| US07 | Usuario | Ver resumen general de rendimiento | Ver progreso general | 1 | Visualizar estadísticas personales | Usuario accede a dashboard | Entra a su dashboard | Se muestran estadísticas de rendimiento | ALTA | - |
| US08 | Administrador | Ver estadísticas generales del sistema | Visión panorámica de métricas | 1 | Visualizar estadísticas de usuarios | Administrador accede al sistema | Accede a sección de estadísticas | Se muestran estadísticas generales del sistema | BAJA | - |

                                                                