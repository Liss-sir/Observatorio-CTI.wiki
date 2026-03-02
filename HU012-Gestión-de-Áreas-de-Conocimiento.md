# HU012 – Gestión de Áreas de Conocimiento

**Rol:** Administrador  

---

## Descripción

Como administrador, quiero gestionar las áreas de conocimiento para organizar correctamente la información del sistema y relacionarla con etapas, tendencias y proyecciones.

---

## Criterios de Aceptación

- El sistema debe permitir crear un área de conocimiento.
- El sistema debe permitir modificar un área de conocimiento.
- El sistema debe permitir visualizar un área de conocimiento.
- El sistema debe permitir listar las áreas de conocimiento.
- El sistema debe permitir cambiar el estado del área de conocimiento.
- Los estados disponibles son:
  - Habilitado
  - Deshabilitado
- El sistema debe validar el nombre del área de conocimiento.

---

## Escenarios (Given / When / Then)

### Escenario 1: Crear área de conocimiento
**Given** que el administrador está en el módulo de áreas  
**When** registra una nueva área de conocimiento  
**Then** el sistema debe guardar el área correctamente  

---

### Escenario 2: Modificar área de conocimiento
**Given** que existe un área registrada  
**When** el administrador edita su información y guarda  
**Then** el sistema debe actualizar el área correctamente  

---

### Escenario 3: Cambiar estado del área
**Given** que existe un área registrada  
**When** el administrador cambia su estado  
**Then** el sistema debe guardar el nuevo estado correctamente  

---

### Escenario 4: Visualizar área de conocimiento
**Given** que el administrador selecciona un área  
**When** accede al detalle  
**Then** el sistema debe mostrar la información completa del área  

---

### Escenario 5: Listar áreas de conocimiento
**Given** que el administrador accede al listado de áreas  
**When** el sistema carga la información  
**Then** debe mostrarse el listado completo de áreas  