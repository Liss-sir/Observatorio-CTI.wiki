# HU016 – Gestión de Catálogos Tecnológicos

**Rol:** Administrador  

---

## Descripción

Como administrador, quiero gestionar los catálogos tecnológicos del sistema para mantener actualizadas las clasificaciones usadas en las líneas tecnológicas y filtros del módulo de perfiles ocupacionales.

---

## Criterios de Aceptación

- El sistema debe permitir crear una etapa de desarrollo o tendencia actual.
- Para crear una etapa son necesarios los siguientes campos:
  - Nombre de la etapa
  - Área de conocimiento
- El sistema debe permitir modificar una etapa de desarrollo o tendencia actual.
- Los campos modificables de una etapa de desarrollo son:
  - Nombre de la etapa
  - Área de conocimiento
- El sistema debe permitir visualizar una etapa de desarrollo o tendencia actual.
- El sistema debe permitir listar una etapa de desarrollo o tendencia actual.
- El sistema debe permitir cambiar el estado de la etapa de desarrollo.
- Los estados disponibles son:
  - Habilitado
  - Deshabilitado

- El sistema debe permitir crear tendencias tecnológicas emergentes.
- Para crear una tendencia son necesarios los siguientes campos:
  - Nombre de la tendencia
  - Área de conocimiento
- El sistema debe permitir modificar tendencias tecnológicas emergentes.
- Los campos modificables de una tendencia son:
  - Nombre de la tendencia
  - Área de conocimiento
- El sistema debe permitir visualizar tendencias tecnológicas emergentes.
- El sistema debe permitir listar tendencias tecnológicas emergentes.
- El sistema debe permitir cambiar el estado de la tendencia tecnológica.
- Los estados disponibles son:
  - Habilitado
  - Deshabilitado

- El sistema debe permitir crear una proyección a futuro en años.
- Para crear una proyección son necesarios los siguientes campos:
  - Nombre de la proyección
  - Área de conocimiento
  - Duración (Años)
- El sistema debe permitir modificar una proyección a futuro en años.
- Los campos modificables de una proyección son:
  - Nombre de la proyección
  - Área de conocimiento
  - Duración (Años)
- El sistema debe permitir visualizar una proyección a futuro en años.
- El sistema debe permitir listar una proyección a futuro en años.
- El sistema debe permitir cambiar el estado de la proyección a futuro.
- Los estados disponibles son:
  - Habilitado
  - Deshabilitado

---

## Escenarios (Given / When / Then)

### Escenario 1: Crear etapa de desarrollo
**Given** que el administrador accede al catálogo de etapas de desarrollo  
**When** registra una etapa con nombre y área de conocimiento  
**Then** el sistema debe guardar la etapa correctamente  

---

### Escenario 2: Cambiar estado de etapa de desarrollo
**Given** que existe una etapa registrada  
**When** el administrador cambia su estado (Habilitado / Deshabilitado)  
**Then** el sistema debe guardar el nuevo estado correctamente  

---

### Escenario 3: Crear tendencia tecnológica emergente
**Given** que el administrador accede al catálogo de tendencias tecnológicas emergentes  
**When** registra una tendencia con nombre y área de conocimiento  
**Then** el sistema debe guardar la tendencia correctamente  

---

### Escenario 4: Cambiar estado de tendencia tecnológica
**Given** que existe una tendencia registrada  
**When** el administrador cambia su estado  
**Then** el sistema debe guardar el nuevo estado correctamente  

---

### Escenario 5: Crear proyección a futuro en años
**Given** que el administrador accede al catálogo de proyección a futuro  
**When** registra una proyección con nombre, área y duración en años  
**Then** el sistema debe guardar la proyección correctamente  

---

### Escenario 6: Cambiar estado de proyección a futuro
**Given** que existe una proyección registrada  
**When** el administrador cambia su estado  
**Then** el sistema debe guardar el nuevo estado correctamente  