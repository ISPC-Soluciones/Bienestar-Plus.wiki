DIAGRAMA ENTIDAD RELACION :[DER](https://drive.google.com/file/d/1JhCnh019Dz84SK29afZfn8fGsV-EbFYt/view)[BienestarPlus-DER (3).drawio](https://github.com/user-attachments/files/22325904/BienestarPlus-DER.3.drawio)**


##  Diagrama relacional (logico)
**USUARIO**:

_id (PK)_

_nombre_

_email_

_password_

_rol_

**PERFIL_SALUD**: relacion 1 a 1 con USUARIO. Un usuario tiene un perfil de salud.

_id (PK)_

_usuario_id (FK)_

_peso_

_estatura_

_genero_

_fechaNacimiento_

_imc_

_composicionCorporal_

**HABITO**:  1 a N con USUARIO. Un usuario puede tener varios hábitos.

_id (PK)_

_usuario_id (FK)_

_nombre_

_tipoHabito_

_minutosHorasRepeticiones_

_objetivoDeDiasPorSemana_

_activo_

**SEGUIMIENTO_HABITO**:  relacion 1 a N con HABITO. Un hábito puede tener múltiples seguimientos.

_id (PK)_

_habito_id (FK)_

_fecha_

_cumplido_

_descripcion_

_minutos_

_veces_

_horas_

**NOTIFICACION**:  relacion 1 a N con USUARIO. Un usuario puede recibir varias notificaciones.

_id (PK)_

_usuario_id (FK)_

_estado_

_programadaPara_

**RECOMENDACION**:  relacion 1 a N con USUARIO. Un usuario puede tener varias recomendaciones.

_id (PK)_

_usuario_id (FK)_

_titulo_

_descripcion_

**RECURSO_BIENESTAR**: relación 1 a N con USUARIO. Un usuario puede acceder a múltiples recursos.

_id (PK)_

_usuario_id (FK)_

_titulo_
`_descripcion_

_tipoRecurso_


***


# Diagrama Físico

**Tabla usuario**

id: UUID (Llave Primaria)

nombre: VARCHAR(100) 

email: VARCHAR(150) 

password: VARCHAR(200)

rol: VARCHAR(50) 

**Tabla perfil_salud**

id: UUID (Llave Primaria)

usuario_id: UUID (Llave Foránea )

peso: FLOAT

estatura: FLOAT

genero: VARCHAR(20)

fechaNacimiento: DATE

imc: FLOAT

composicionCorporal: VARCHAR(150)

**Tabla habito**

id: UUID (Llave Primaria)

usuario_id: UUID (Llave Foránea a usuario.id, No Nulo, con ON DELETE CASCADE)

nombre: VARCHAR(100) (No Nulo)

tipoHabito: VARCHAR(100)

minutosHorasRepeticiones: VARCHAR(100)

objetivoDeDiasPorSemana: INT

activo: BOOLEAN (Valor por defecto TRUE)

Tabla seguimiento_habito

id: UUID (Llave Primaria, autogenerada)

habito_id: UUID (Llave Foránea a habito.id, No Nulo, con ON DELETE CASCADE)

fecha: DATE (No Nulo)

cumplido: BOOLEAN (Valor por defecto FALSE)

descripcion: TEXT

minutos: INT

veces: INT

horas: INT

**Tabla notificacion**

id: UUID (Llave Primaria, autogenerada)

usuario_id: UUID (Llave Foránea a usuario.id, No Nulo, con ON DELETE CASCADE)

estado: VARCHAR(50)

programadaPara: TIMESTAMP

Tabla recomendacion

id: UUID (Llave Primaria, autogenerada)

usuario_id: UUID (Llave Foránea a usuario.id, No Nulo, con ON DELETE CASCADE)

titulo: VARCHAR(150)

descripcion: TEXT

**Tabla recurso_bienestar**

id: UUID (Llave Primaria, autogenerada)

usuario_id: UUID (Llave Foránea )

titulo: VARCHAR(150)

descripcion: TEXT

tipoRecurso: VARCHAR(100)



***


**ARCHIVO SCRIPT**: [script ql](https://drive.google.com/file/d/1yB0J3W6rDO1lkGnvAPc4yOQWlUOwP79r/view?usp=sharing)

