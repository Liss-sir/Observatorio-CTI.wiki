# HU006 – Gestión de Líneas Tecnológicas

**Rol:** Administrador  

---

## Descripción

Como administrador, quiero gestionar las líneas tecnológicas para clasificar correctamente las necesidades registradas en el sistema.

---

## Criterios de Aceptación

- El sistema debe permitir crear una línea tecnológica.
- Para crear una línea tecnológica se requieren: etapa de desarrollo o tendencia actual, tendencias tecnológicas emergentes y proyección a futuro.
- El sistema debe permitir modificar una línea tecnológica.
- El sistema debe permitir visualizar una línea tecnológica.
- El sistema debe permitir listar líneas tecnológicas.
- El sistema debe permitir generar reportes de líneas tecnológicas.
- El sistema debe permitir gestionar (crear/modificar/visualizar/listar) etapas de desarrollo.
- El sistema debe permitir gestionar (crear/modificar/visualizar/listar) tendencias tecnológicas emergentes.
- El sistema debe permitir gestionar (crear/modificar/visualizar/listar) proyección a futuro en años.

---

## Escenarios (Given / When / Then)

### Escenario 1: Crear línea tecnológica con campos obligatorios
**Given** que el administrador está en el módulo de líneas tecnológicas  
**When** crea una línea con etapa de desarrollo, tendencias emergentes y proyección a futuro  
**Then** el sistema debe guardar la línea tecnológica correctamente  

---

### Escenario 2: Modificar línea tecnológica
**Given** que existe una línea tecnológica registrada  
**When** el administrador edita su información y guarda  
**Then** el sistema debe actualizar la línea tecnológica  

---

### Escenario 3: Visualizar línea tecnológica
**Given** que el administrador selecciona una línea tecnológica  
**When** accede al detalle  
**Then** el sistema debe mostrar la línea y sus componentes asociados  

---

### Escenario 4: Listar líneas tecnológicas
**Given** que el administrador accede al listado de líneas tecnológicas  
**When** el sistema carga la información  
**Then** debe mostrarse el listado completo  

---

### Escenario 5: Generar reporte de líneas tecnológicas
**Given** que existen líneas tecnológicas registradas  
**When** el administrador solicita generar reporte  
**Then** el sistema debe generar el reporte correspondiente  

---

### Escenario 6: Gestionar catálogo de Etapas de Desarrollo
**Given** que el administrador accede al catálogo de etapas de desarrollo  
**When** crea/modifica/visualiza/lista una etapa  
**Then** el sistema debe reflejar los cambios en el catálogo  

---

### Escenario 7: Gestionar catálogo de Tendencias Tecnológicas Emergentes
**Given** que el administrador accede al catálogo de tendencias emergentes  
**When** crea/modifica/visualiza/lista una tendencia  
**Then** el sistema debe reflejar los cambios en el catálogo  

---

### Escenario 8: Gestionar catálogo de Proyección a Futuro
**Given** que el administrador accede al catálogo de proyección a futuro  
**When** crea/modifica/visualiza/lista una proyección en años  
**Then** el sistema debe reflejar los cambios en el catálogo  