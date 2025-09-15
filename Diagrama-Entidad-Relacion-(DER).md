DIAGRAMA ENTIDAD RELACION :[DER](https://drive.google.com/file/d/1JhCnh019Dz84SK29afZfn8fGsV-EbFYt/view)[BienestarPlus-DER (3).drawio](https://github.com/user-attachments/files/22325904/BienestarPlus-DER.3.drawio)**


##  Diagrama relacional (logico)
**USUARIO**:

id (PK)

nombre

email

password

rol

**PERFIL_SALUD**: relacion 1 a 1 con USUARIO. Un usuario tiene un perfil de salud.

id (PK)

usuario_id (FK)

peso

estatura

genero

fechaNacimiento

imc

composicionCorporal

**HABITO**:  1 a N con USUARIO. Un usuario puede tener varios hábitos.

id (PK)

usuario_id (FK)

nombre

tipoHabito

minutosHorasRepeticiones

objetivoDeDiasPorSemana

activo

**SEGUIMIENTO_HABITO**:  relacion 1 a N con HABITO. Un hábito puede tener múltiples seguimientos.

id (PK)

habito_id (FK)

fecha

cumplido

descripcion

minutos

veces

horas

**NOTIFICACION**:  relacion 1 a N con USUARIO. Un usuario puede recibir varias notificaciones.

id (PK)

usuario_id (FK)

estado

programadaPara

**RECOMENDACION**:  relacion 1 a N con USUARIO. Un usuario puede tener varias recomendaciones.

id (PK)

usuario_id (FK)

titulo

descripcion

**RECURSO_BIENESTAR**: relación 1 a N con USUARIO. Un usuario puede acceder a múltiples recursos.

id (PK)

usuario_id (FK)

titulo

descripcion

tipoRecurso

enlace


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



**ARCHIVO SCRIPT**: [script ql](https://drive.google.com/file/d/1yB0J3W6rDO1lkGnvAPc4yOQWlUOwP79r/view?usp=sharing)

