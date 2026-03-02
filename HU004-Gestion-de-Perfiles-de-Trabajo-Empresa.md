# HU004 – Gestión de Perfiles de Trabajo (Empresa)

**Rol:** Empresa  

---

## Descripción

Como empresa, quiero crear y gestionar mis perfiles de trabajo para registrar mis necesidades empresariales dentro del sistema.

---

## Criterios de Aceptación

- El sistema debe permitir a la empresa crear perfiles de trabajo.
- Para crear un perfil son obligatorios los siguientes campos:
  - Nombre del perfil ocupacional
  - Descripción
  - Línea tecnológica
  - Nivel de formación
  - Cupos
- El sistema debe permitir a la empresa modificar únicamente los perfiles creados por ella.
- El sistema debe impedir que la empresa modifique perfiles creados por otros usuarios.
- El sistema debe permitir visualizar perfiles de trabajo.
- El sistema debe permitir listar perfiles de trabajo.
- El sistema debe contar con un botón “Mis creaciones” para filtrar únicamente los perfiles creados por la empresa autenticada.
- Las acciones realizadas deben registrarse en el historial del sistema.

---

## Escenarios (Given / When / Then)

### Escenario 1: Crear perfil de trabajo (Empresa)
**Given** que la empresa tiene sesión iniciada  
**When** registra un nuevo perfil de trabajo  
**Then** el sistema debe guardar el perfil asociado a esa empresa  

---

### Escenario 2: Modificar perfil propio
**Given** que la empresa tiene un perfil creado por ella  
**When** edita la información y guarda  
**Then** el sistema debe actualizar el perfil correctamente  

---

### Escenario 3: Restricción para modificar perfiles ajenos
**Given** que la empresa intenta acceder a un perfil que no le pertenece  
**When** intenta modificarlo  
**Then** el sistema debe bloquear la acción  

---

### Escenario 4: Visualizar perfil de trabajo
**Given** que la empresa selecciona uno de sus perfiles  
**When** accede al detalle  
**Then** el sistema debe mostrar la información completa del perfil  

---

### Escenario 5: Listar perfiles de la empresa
**Given** que la empresa accede al módulo de perfiles  
**When** solicita ver el listado  
**Then** el sistema debe mostrar los perfiles disponibles según los filtros aplicados  