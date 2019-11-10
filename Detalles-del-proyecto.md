Welcome to the TecnologiasWeb wiki!
CRUD
EntityFrameworkCore
DTOs

Tablas
1.	Persona
2.	Estudiante
3.	Profesor
4.	Cursos
5.	Materia
Interface
1.	Auditable

**Persona**
* Id
* Nombre
* Apellidos
* Sexo
* Cedula
* FechaNac
* Nacionalidad
* Telefono
* Direccion
* Codigo

**Estudiante**
* Id
* Matricula
* Tutor
* FechIngreso
* Estado
* PersonaId

**Profesor**
* Id
* NivelAca
* CursoId
* Sueldo
* PersonaId

**Cursos**
* Id
* Nombre
* Detalles
* Lugar
* Codigo

**Materia**
* Id
* Titulo
* Codigo

**Persona_Materia**
* Id
* PersonaId
* MateriaId
* CursoId
* Tipo






