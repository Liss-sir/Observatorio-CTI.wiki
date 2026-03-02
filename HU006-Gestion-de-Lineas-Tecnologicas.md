# HU006 – Gestión de Líneas Tecnológicas

**Rol:** Administrador  

---

## Descripción

Como administrador, quiero gestionar las líneas tecnológicas para clasificar correctamente las necesidades empresariales registradas en el sistema.

---

## Criterios de Aceptación

- El sistema debe permitir crear una línea tecnológica.
- Para crear una línea tecnológica son obligatorios los siguientes campos:
  - Nombre de la línea tecnológica
  - Etapa de Desarrollo o Tendencia Actual
  - Tendencias Tecnológicas Emergentes
  - Proyección a Futuro
- El sistema debe permitir modificar una línea tecnológica.
- Los campos modificables son:
  - Nombre de la línea tecnológica
  - Etapa de Desarrollo o Tendencia Actual
  - Tendencias Tecnológicas Emergentes
  - Proyección a Futuro
- El sistema debe permitir visualizar una línea tecnológica.
- El sistema debe permitir listar las líneas tecnológicas.
- El sistema debe permitir cambiar el estado de la línea tecnológica.
- Los estados disponibles son:
  - Habilitado
  - Deshabilitado
- Las acciones realizadas deben registrarse en el historial del sistema.

---

## Escenarios (Given / When / Then)

### Escenario 1: Crear línea tecnológica
**Given** que el administrador está en el módulo de líneas tecnológicas  
**When** registra una línea con los campos obligatorios  
**Then** el sistema debe guardar la línea tecnológica correctamente  

---

### Escenario 2: Modificar línea tecnológica
**Given** que existe una línea tecnológica registrada  
**When** el administrador edita su información y guarda  
**Then** el sistema debe actualizar la línea tecnológica  

---

### Escenario 3: Cambiar estado de línea tecnológica
**Given** que existe una línea tecnológica registrada  
**When** el administrador cambia su estado  
**Then** el sistema debe guardar el nuevo estado correctamente  

---

### Escenario 4: Visualizar línea tecnológica
**Given** que el administrador selecciona una línea tecnológica  
**When** accede al detalle  
**Then** el sistema debe mostrar la información completa de la línea  

---

### Escenario 5: Listar líneas tecnológicas
**Given** que el administrador accede al listado de líneas tecnológicas  
**When** el sistema carga la información  
**Then** debe mostrarse el listado completo  