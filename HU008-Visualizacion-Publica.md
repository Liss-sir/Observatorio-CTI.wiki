# HU008 – Visualización Pública

**Rol:** Visitante  

---

## Descripción

Como visitante (usuario no autenticado), quiero visualizar información pública del sistema para conocer los perfiles ocupacionales registrados y navegar por la plataforma sin necesidad de iniciar sesión.

---

## Criterios de Aceptación

- El sistema debe permitir a los visitantes visualizar perfiles ocupacionales.
- El sistema debe permitir a los visitantes navegar por la plataforma.
- El sistema no debe permitir a los visitantes crear, modificar o eliminar información.
- El sistema debe restringir el acceso a módulos administrativos.
- El sistema debe permitir visualizar los créditos del sistema sin autenticación.

---

## Escenarios (Given / When / Then)

### Escenario 1: Visualizar perfiles como visitante
**Given** que el usuario es visitante (no autenticado)  
**When** accede a la sección de perfiles ocupacionales  
**Then** el sistema debe mostrar los perfiles disponibles  

---

### Escenario 2: Navegar por secciones públicas
**Given** que el usuario es visitante  
**When** navega por la plataforma  
**Then** el sistema debe permitir la navegación sin requerir inicio de sesión  
