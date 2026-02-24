# HU002 – Administración de Usuarios

**Rol:** Administrador  

---

## Descripción

Como administrador, quiero gestionar usuarios del sistema para administrar sus roles y permisos.

---

## Criterios de Aceptación

- El sistema debe permitir visualizar usuarios registrados.
- El sistema debe permitir listar usuarios registrados.
- El sistema debe permitir modificar la información de usuarios.
- El sistema debe permitir habilitar usuarios.
- El sistema debe permitir deshabilitar usuarios.

---

## Escenarios (Given / When / Then)

### Escenario 1: Visualizar usuarios
**Given** que el administrador ha iniciado sesión  
**When** accede al módulo de usuarios  
**Then** el sistema debe mostrar la lista de usuarios registrados  

---

### Escenario 2: Editar usuario
**Given** que el administrador visualiza un usuario  
**When** modifica su información  
**Then** el sistema debe actualizar los datos correctamente  

---

### Escenario 3: Cambiar rol
**Given** que el administrador selecciona un usuario  
**When** cambia el rol asignado  
**Then** el sistema debe actualizar los permisos del usuario  

---

### Escenario 4: Desactivar usuario
**Given** que el administrador selecciona un usuario activo  
**When** decide desactivarlo  
**Then** el usuario no podrá iniciar sesión  

---

### Escenario 5: Eliminar usuario
**Given** que el administrador selecciona un usuario  
**When** confirma la eliminación  
**Then** el sistema debe eliminar el registro del usuario  