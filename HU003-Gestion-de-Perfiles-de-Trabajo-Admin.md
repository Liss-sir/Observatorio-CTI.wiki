# HU003 – Gestión de Perfiles de Trabajo (Admin)

**Rol:** Administrador  

---

## Descripción

Como administrador, quiero gestionar perfiles de trabajo para registrar y administrar las necesidades empresariales dentro del sistema.

---

## Criterios de Aceptación

- El sistema debe permitir crear perfiles de trabajo.
- Para crear un perfil de trabajo son obligatorios los siguientes campos:
  - Nombre del perfil ocupacional
  - Descripción
  - Línea tecnológica
  - Nivel de formación
  - Cupos (Cantidad de personas requeridas)
- El sistema debe permitir modificar perfiles de trabajo.
- Los campos modificables del perfil ocupacional son:
  - Nombre del perfil ocupacional
  - Descripción
  - Nivel de formación
  - Cupos
- El sistema debe permitir visualizar perfiles de trabajo.
- El sistema debe permitir listar perfiles de trabajo.
- La vigencia del perfil ocupacional es de 12 meses.
- Cumplido el plazo de 12 meses, el perfil debe cambiar automáticamente a estado deshabilitado.
- El sistema debe permitir generar reporte de perfiles de trabajo.
- Las acciones realizadas deben registrarse en el historial del sistema.

---

## Escenarios (Given / When / Then)

### Escenario 1: Crear perfil de trabajo
**Given** que el administrador está en el módulo de perfiles  
**When** registra un nuevo perfil con los campos obligatorios  
**Then** el sistema debe guardar el perfil correctamente  

---

### Escenario 2: Modificar perfil de trabajo
**Given** que existe un perfil registrado  
**When** el administrador edita los campos permitidos y guarda  
**Then** el sistema debe actualizar el perfil correctamente  

---

### Escenario 3: Visualizar perfil de trabajo
**Given** que el administrador selecciona un perfil  
**When** accede al detalle  
**Then** el sistema debe mostrar la información completa del perfil  

---

### Escenario 4: Listar perfiles de trabajo
**Given** que el administrador accede al listado de perfiles  
**When** el sistema carga la información  
**Then** debe mostrarse el listado completo  

---

### Escenario 5: Vigencia automática de 12 meses
**Given** que un perfil cumple 12 meses desde su fecha de creación  
**When** el sistema valida la vigencia  
**Then** el perfil debe cambiar automáticamente a estado deshabilitado  

---

### Escenario 6: Generar reporte de perfiles
**Given** que existen perfiles registrados  
**When** el administrador solicita generar reporte  
**Then** el sistema debe generar el reporte correspondiente  