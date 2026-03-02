# HU014 – Generación de Reportes Estadísticos

**Rol:** Administrador  

---

## Descripción

Como administrador, quiero generar reportes estadísticos en formato PDF para análisis institucional y toma de decisiones.

---

## Criterios de Aceptación

- El sistema debe permitir generar reportes estadísticos de manera global.
- El sistema debe permitir generar reportes estadísticos de manera individual.
- El sistema debe permitir exportar los reportes en formato .pdf.
- Los reportes deben incluir:
  - Título
  - Fecha de descarga
  - Hora de descarga
  - Filtros aplicados
  - Gráfica estadística
  - Tabla detallada de los datos exportados.

---

## Escenarios (Given / When / Then)

### Escenario 1: Generar reporte global
**Given** que el administrador se encuentra en el módulo de estadísticas  
**When** selecciona generar reporte global  
**Then** el sistema debe generar el archivo PDF con la información correspondiente  

---

### Escenario 2: Generar reporte individual
**Given** que el administrador selecciona un análisis específico  
**When** solicita generar reporte individual  
**Then** el sistema debe generar el archivo PDF correspondiente  

---

### Escenario 3: Exportar reporte con filtros aplicados
**Given** que el administrador aplicó filtros por mes y/o año  
**When** genera el reporte  
**Then** el PDF debe incluir los filtros aplicados y la información filtrada  