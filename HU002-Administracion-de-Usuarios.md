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
**Given** que el administrador accede al módulo de usuarios  
**When** consulta la lista de usuarios  
**Then** el sistema debe mostrar todos los usuarios registrados  

---

### Escenario 2: Modificar usuario
**Given** que el administrador selecciona un usuario  
**When** edita su información y guarda los cambios  
**Then** el sistema debe actualizar la información correctamente  

---

### Escenario 3: Habilitar usuario
**Given** que un usuario está deshabilitado  
**When** el administrador lo habilita  
**Then** el usuario debe poder iniciar sesión  

---

### Escenario 4: Deshabilitar usuario
**Given** que el administrador deshabilita un usuario  
**When** el usuario intenta iniciar sesión  
**Then** el sistema debe impedir el acceso  