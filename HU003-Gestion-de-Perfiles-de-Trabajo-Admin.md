# HU003 – Gestión de Perfiles de Trabajo (Admin)

**Rol:** Administrador  

---

## Descripción

Como administrador, quiero gestionar perfiles de trabajo para estructurar correctamente la información relacionada con las necesidades tecnológicas.

---

## Criterios de Aceptación

- El sistema debe permitir crear perfiles de trabajo.
- El sistema debe permitir modificar perfiles de trabajo.
- El sistema debe permitir visualizar perfiles de trabajo.
- El sistema debe permitir listar perfiles de trabajo.
- El sistema debe permitir generar reportes de perfiles de trabajo.
- Los perfiles deben tener vigencia de 12 meses.
- Al cumplir 12 meses, el sistema debe deshabilitarlos automáticamente.

---

## Escenarios (Given / When / Then)

### Escenario 1: Crear perfil
**Given** que el administrador está en el módulo de perfiles  
**When** registra un nuevo perfil de trabajo  
**Then** el sistema debe guardarlo correctamente  

---

### Escenario 2: Modificar perfil
**Given** que existe un perfil registrado  
**When** el administrador edita su información  
**Then** el sistema debe actualizar el perfil  

---

### Escenario 3: Visualizar perfil
**Given** que el administrador selecciona un perfil  
**When** accede al detalle  
**Then** el sistema debe mostrar la información completa  

---

### Escenario 4: Listar perfiles
**Given** que el administrador accede al listado  
**When** el sistema carga la información  
**Then** debe mostrarse la lista completa de perfiles  

---

### Escenario 5: Vigencia automática (12 meses)
**Given** que un perfil cumple 12 meses desde su fecha de creación  
**When** el sistema valida la vigencia  
**Then** el perfil debe cambiar automáticamente a estado deshabilitado  

---

### Escenario 6: Generar reporte
**Given** que existen perfiles registrados  
**When** el administrador solicita generar reporte  
**Then** el sistema debe generar el reporte correspondiente  