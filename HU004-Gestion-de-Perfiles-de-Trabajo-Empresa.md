# HU004 – Gestión de Perfiles de Trabajo (Empresa)

**Rol:** Empresa  

---

## Descripción

Como empresa, quiero crear, modificar, visualizar y eliminar perfiles de trabajo para registrar adecuadamente mis necesidades tecnológicas.

---

## Criterios de Aceptación

- La empresa debe poder crear perfiles de trabajo.
- La empresa debe poder modificar sus propios perfiles de trabajo.
- La empresa debe poder visualizar perfiles de trabajo.
- La empresa debe poder listar perfiles de trabajo.

---

## Escenarios (Given / When / Then)

### Escenario 1: Crear perfil de trabajo (Empresa)
**Given** que la empresa tiene sesión iniciada  
**When** registra un nuevo perfil de trabajo  
**Then** el sistema debe guardar el perfil asociado a esa empresa  

---

### Escenario 2: Modificar perfil propio
**Given** que la empresa tiene un perfil de trabajo creado por ella  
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
**When** accede al detalle del perfil  
**Then** el sistema debe mostrar la información completa del perfil  

---

### Escenario 5: Listar perfiles de la empresa
**Given** que la empresa accede al módulo de perfiles  
**When** solicita ver el listado  
**Then** el sistema debe mostrar los perfiles asociados a la empresa  