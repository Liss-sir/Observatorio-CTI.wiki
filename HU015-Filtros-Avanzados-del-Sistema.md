# HU015 – Filtros Avanzados del Sistema

**Rol:** Administrador / Empresa  

---

## Descripción

Como usuario del sistema, quiero contar con filtros avanzados en los módulos definidos para segmentar la información y facilitar la consulta de registros.

---

## Criterios de Aceptación

- El sistema debe contar con un botón que filtra por mis creaciones en los siguientes módulos para los usuarios registrados:
  - Perfiles ocupacionales.
- El sistema debe contar con una barra de filtrado para los administradores por su estado en los siguientes módulos:
  - Gestión de usuarios.
  - Blog de sugerencias.
- El sistema debe contar con una barra de filtrado por mes y/o año en el módulo de estadísticas.
- El sistema debe contar con una barra lateral de filtrado en el módulo de perfiles ocupacionales por:
  - Líneas tecnológicas.
  - Etapas de desarrollo.
  - Tendencias tecnológicas.
  - Proyección a futuro.

---

## Escenarios (Given / When / Then)

### Escenario 1: Filtrar por “Mis creaciones” en perfiles ocupacionales
**Given** que el usuario tiene sesión iniciada  
**When** activa el botón “Mis creaciones” en perfiles ocupacionales  
**Then** el sistema debe mostrar únicamente los perfiles ocupacionales creados por el usuario  

---

### Escenario 2: Filtrar usuarios por estado (Administrador)
**Given** que el administrador accede al módulo de gestión de usuarios  
**When** aplica el filtro por estado (Habilitado / Deshabilitado)  
**Then** el sistema debe mostrar únicamente los usuarios que coinciden con el estado seleccionado  

---

### Escenario 3: Filtrar sugerencias por estado (Administrador)
**Given** que el administrador accede al módulo del blog de sugerencias  
**When** aplica el filtro por estado  
**Then** el sistema debe mostrar únicamente las sugerencias que coinciden con el estado seleccionado  

---

### Escenario 4: Filtrar estadísticas por mes y/o año
**Given** que el administrador se encuentra en el módulo de estadísticas  
**When** aplica un filtro por mes y/o año  
**Then** el sistema debe actualizar las gráficas y resultados según el filtro aplicado  

---

### Escenario 5: Filtrar perfiles ocupacionales por filtros laterales
**Given** que el usuario accede al módulo de perfiles ocupacionales  
**When** selecciona filtros por línea tecnológica, etapa, tendencia o proyección  
**Then** el sistema debe actualizar el listado mostrando los perfiles que cumplan con los filtros seleccionados  