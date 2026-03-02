# HU011 – Gestión de Programas de Formación

**Rol:** Administrador  

---

## Descripción

Como administrador, quiero gestionar los programas de formación para registrar y controlar la oferta académica del sistema.

---

## Criterios de Aceptación

- El sistema debe permitir crear un programa de formación.
- Para crear un programa son obligatorios los siguientes campos:
  - Código del programa
  - Nombre del programa
  - Nivel de formación (Técnico, Tecnólogo, Operario, Auxiliar)
  - Modalidad (Presencial, Virtual)
  - Cupos
  - Fecha de inicio
  - Fecha de fin
- El sistema debe permitir modificar un programa de formación.
- El sistema debe permitir cambiar el estado del programa.
- Los estados disponibles son:
  - Habilitado
  - Deshabilitado
- El sistema debe permitir visualizar un programa de formación.
- El sistema debe permitir listar los programas de formación.
- El sistema debe permitir filtrar programas por estado.

---

## Escenarios (Given / When / Then)

### Escenario 1: Crear programa de formación
**Given** que el administrador está en el módulo de programas  
**When** registra un nuevo programa con todos los campos obligatorios  
**Then** el sistema debe guardar el programa correctamente  

---

### Escenario 2: Modificar programa de formación
**Given** que existe un programa registrado  
**When** el administrador edita su información y guarda  
**Then** el sistema debe actualizar el programa correctamente  

---

### Escenario 3: Cambiar estado del programa
**Given** que existe un programa registrado  
**When** el administrador cambia su estado  
**Then** el sistema debe guardar el nuevo estado correctamente  

---

### Escenario 4: Visualizar programa
**Given** que el administrador selecciona un programa  
**When** accede al detalle  
**Then** el sistema debe mostrar la información completa del programa  

---

### Escenario 5: Listar programas
**Given** que el administrador accede al listado de programas  
**When** el sistema carga la información  
**Then** debe mostrarse el listado completo de programas  