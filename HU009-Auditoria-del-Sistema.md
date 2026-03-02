# HU009 – Auditoría del Sistema

**Rol:** Sistema  

---

## Descripción

Como sistema, quiero registrar las acciones realizadas dentro de la plataforma para garantizar trazabilidad, control y seguimiento de actividades realizadas por los usuarios.

---

## Criterios de Aceptación

- Todas las acciones relevantes realizadas dentro del sistema deben contar con un registro histórico.
- El registro debe incluir:
  - Usuario que realizó la acción.
  - Acción realizada.
  - Fecha.
  - Hora.
- Las acciones registradas incluyen, pero no se limitan a:
  - Creación, modificación y cambio de estado de usuarios.
  - Creación, modificación y cambio de estado de perfiles ocupacionales.
  - Creación y modificación de líneas tecnológicas.
  - Creación y modificación de programas de formación.
  - Creación y modificación de áreas de conocimiento.
  - Creación y modificación de sugerencias.
  - Generación de reportes.
- El historial debe poder consultarse.
- El registro histórico no debe ser modificable ni eliminable por los usuarios.

---

## Escenarios (Given / When / Then)

### Escenario 1: Registrar acción en el historial
**Given** que un usuario realiza una acción en el sistema  
**When** la acción se completa  
**Then** el sistema debe guardar un registro con usuario, fecha, hora y acción  

---

### Escenario 2: Consultar registro histórico
**Given** que existen acciones registradas  
**When** un usuario autorizado consulta el historial  
**Then** el sistema debe mostrar las acciones almacenadas  

---

### Escenario 3: Intentar modificar registro histórico
**Given** que un usuario intenta modificar un registro del historial  
**When** realiza la acción  
**Then** el sistema debe impedir la modificación del registro  