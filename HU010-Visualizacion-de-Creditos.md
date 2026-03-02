# HU010 – Visualización de Créditos

**Rol:** Todos  

---

## Descripción

Como usuario del sistema, quiero visualizar la sección de créditos para conocer las personas responsables del desarrollo de la plataforma.

---

## Criterios de Aceptación

- El sistema debe contar con una sección de créditos.
- Los créditos deben incluir la siguiente información de cada integrante:
  - Nombre completo
  - Foto
  - Área
  - Rol
  - Correo electrónico
- La sección de créditos debe ser visible para todos los usuarios.
- No debe requerir autenticación para visualizar los créditos.

---

## Escenarios (Given / When / Then)

### Escenario 1: Visualizar créditos del sistema
**Given** que el usuario accede a la sección de créditos  
**When** el sistema carga la información  
**Then** debe mostrar nombre completo, foto, área, rol y correo electrónico de los desarrolladores  