# HU002 – Administración de Usuarios

**Rol:** Administrador  

---

## Descripción

Como administrador, quiero gestionar los usuarios registrados en la plataforma para controlar su acceso y estado dentro del sistema.

---

## Criterios de Aceptación

- El sistema debe permitir visualizar los usuarios registrados.
- El sistema debe permitir listar los usuarios registrados.
- El sistema debe permitir modificar la información de los usuarios.
- El sistema debe permitir cambiar el estado de los usuarios.
- Los estados disponibles son:
  - Habilitado
  - Deshabilitado
- El sistema debe contar con una barra de filtrado por estado en el módulo de gestión de usuarios.
- El sistema debe registrar las acciones realizadas en el historial del sistema.

---

## Escenarios (Given / When / Then)

### Escenario 1: Visualizar usuarios
**Given** que el administrador accede al módulo de usuarios  
**When** consulta la lista de usuarios  
**Then** el sistema debe mostrar todos los usuarios registrados  

---

### Escenario 2: Modificar usuario
**Given** que el administrador selecciona un usuario  
**When** edita su información y guarda los cambios  
**Then** el sistema debe actualizar la información correctamente  

---

### Escenario 3: Cambiar estado del usuario
**Given** que existe un usuario registrado  
**When** el administrador cambia su estado a Deshabilitado  
**Then** el sistema debe impedir el acceso del usuario  

---

### Escenario 4: Filtrar usuarios por estado
**Given** que el administrador se encuentra en el módulo de usuarios  
**When** aplica el filtro por estado (Habilitado / Deshabilitado)  
**Then** el sistema debe mostrar únicamente los usuarios que coinciden con el estado seleccionado  