# HU008 – Visualización Pública

**Rol:** Visitante  

---

## Descripción

Como visitante, quiero visualizar información pública del observatorio para conocer las necesidades tecnológicas registradas y las tendencias identificadas.

---

## Criterios de Aceptación

- El sistema debe permitir a los visitantes visualizar perfiles de trabajo.
- El sistema debe permitir a los visitantes navegar por la plataforma.

---

## Escenarios (Given / When / Then)

### Escenario 1: Visualizar perfiles como visitante
**Given** que el usuario es visitante (no autenticado)  
**When** accede a la sección de perfiles de trabajo  
**Then** el sistema debe mostrar los perfiles disponibles  

---

### Escenario 2: Navegar por secciones públicas
**Given** que el usuario es visitante  
**When** navega por la plataforma  
**Then** el sistema debe permitir la navegación sin requerir inicio de sesión  