# HU005 – Gestión de Perfil de Empresa

**Rol:** Empresa  

---

## Descripción

Como empresa, quiero visualizar y modificar mi perfil empresarial para mantener actualizada la información registrada en el sistema.

---

## Criterios de Aceptación

- El sistema debe permitir a la empresa visualizar su perfil.
- El sistema debe permitir a la empresa modificar su perfil.
- Los campos del perfil empresarial incluyen:
  - Nombre de Empresa
  - Correo
  - Razón Social
  - Nombre de Representante Legal
  - Tipo de documento
  - Número de documento
- El sistema debe validar los campos obligatorios.
- El sistema no debe permitir guardar información con campos obligatorios vacíos.
- Las acciones realizadas deben registrarse en el historial del sistema.

---

## Escenarios (Given / When / Then)

### Escenario 1: Visualizar perfil empresarial
**Given** que la empresa tiene sesión iniciada  
**When** accede a la sección de perfil  
**Then** el sistema debe mostrar la información actual registrada  

---

### Escenario 2: Modificar perfil empresarial
**Given** que la empresa está en la sección de editar perfil  
**When** actualiza la información y guarda  
**Then** el sistema debe almacenar los cambios correctamente  

---

### Escenario 3: Validación de campos obligatorios
**Given** que la empresa deja campos obligatorios vacíos  
**When** intenta guardar los cambios  
**Then** el sistema debe mostrar un mensaje de validación y no guardar  