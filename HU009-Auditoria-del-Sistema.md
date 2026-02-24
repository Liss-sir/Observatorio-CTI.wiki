# HU009 – Auditoría del Sistema

**Rol:** Sistema  

---

## Descripción

Como sistema, quiero registrar las acciones realizadas dentro de la plataforma para garantizar trazabilidad y control de actividades.

---

## Criterios de Aceptación

- Las acciones realizadas dentro del sistema deben contar con un registro histórico.
- El registro debe incluir usuario, acción y fecha.
- El historial debe poder consultarse.

---

## Escenarios (Given / When / Then)

### Escenario 1: Registrar acción en el historial
**Given** que un usuario realiza una acción en el sistema  
**When** la acción se completa  
**Then** el sistema debe guardar un registro con usuario, fecha y acción  

---

### Escenario 2: Consultar registro histórico
**Given** que existen acciones registradas  
**When** se consulta el registro histórico  
**Then** el sistema debe mostrar las acciones almacenadas  