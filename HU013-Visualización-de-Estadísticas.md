# HU013 – Visualización de Estadísticas

**Rol:** Administrador  

---

## Descripción

Como administrador, quiero visualizar estadísticas del sistema para analizar la relación entre perfiles ocupacionales (necesidades empresariales) y programas de formación, así como su distribución por línea tecnológica.

---

## Criterios de Aceptación

- El sistema debe contar con un módulo de estadísticas.
- El sistema debe mostrar estadísticas de:
  - Perfiles ocupacionales (Necesidades empresariales vs Programas de formación).
  - Distribución de solicitudes por línea tecnológica.
- Las estadísticas deben mostrarse mediante gráficas.
- El sistema debe contar con una barra de filtrado por mes y/o año.
- El sistema debe actualizar las gráficas según los filtros aplicados.

---

## Escenarios (Given / When / Then)

### Escenario 1: Visualizar estadísticas generales
**Given** que el administrador accede al módulo de estadísticas  
**When** el sistema carga la información  
**Then** debe mostrar las gráficas estadísticas correspondientes  

---

### Escenario 2: Filtrar estadísticas por mes y/o año
**Given** que el administrador se encuentra en el módulo de estadísticas  
**When** aplica un filtro por mes y/o año  
**Then** el sistema debe actualizar las gráficas según el filtro seleccionado  

---

### Escenario 3: Visualizar comparación Necesidades vs Programas
**Given** que existen perfiles ocupacionales y programas registrados  
**When** el administrador consulta la estadística comparativa  
**Then** el sistema debe mostrar la relación entre necesidades empresariales y oferta formativa  