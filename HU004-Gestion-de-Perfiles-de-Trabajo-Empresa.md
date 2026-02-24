# HU004 – Gestión de Perfiles de Trabajo (Empresa)

**Rol:** Empresa  

---

## Descripción

Como empresa, quiero crear, modificar, visualizar y eliminar perfiles de trabajo para registrar adecuadamente mis necesidades tecnológicas.

---

## Criterios de Aceptación

- La empresa debe poder crear perfiles de trabajo.
- La empresa debe poder modificar sus propios perfiles de trabajo.
- La empresa debe poder visualizar perfiles de trabajo.
- La empresa debe poder listar perfiles de trabajo.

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