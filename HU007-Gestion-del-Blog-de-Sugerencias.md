# HU007 – Gestión del Blog de Sugerencias

**Rol:** Administrador / Empresa  

---

## Descripción

Como usuario (Administrador o Empresa), quiero gestionar un blog de sugerencias para permitir la participación y retroalimentación dentro del sistema.

---

## Criterios de Aceptación

- El sistema debe contar con un blog de sugerencias.
- El administrador puede escribir sugerencias en el blog.
- El administrador puede enviar sugerencias al blog.
- El administrador puede modificar sugerencias enviadas.
- El administrador puede cambiar el estado de las sugerencias.
- La empresa puede escribir sugerencias en el blog.
- La empresa puede enviar sugerencias al blog.
- La empresa puede modificar sus sugerencias enviadas.
- La empresa puede deshabilitar sus sugerencias enviadas.

---

## Escenarios (Given / When / Then)

### Escenario 1: Acceso al blog de sugerencias
**Given** que el usuario accede a la plataforma  
**When** ingresa al módulo del blog  
**Then** el sistema debe mostrar la interfaz del blog de sugerencias  

---

### Escenario 2: Escribir sugerencia (Administrador o Empresa)
**Given** que el usuario está en el blog  
**When** redacta una sugerencia  
**Then** el sistema debe permitir guardar la sugerencia  

---

### Escenario 3: Enviar sugerencia (Administrador o Empresa)
**Given** que existe una sugerencia redactada  
**When** el usuario selecciona enviar  
**Then** el sistema debe registrar la sugerencia como enviada  

---

### Escenario 4: Modificar sugerencia enviada (Administrador)
**Given** que el administrador tiene una sugerencia enviada  
**When** edita la sugerencia y guarda  
**Then** el sistema debe actualizar la sugerencia correctamente  

---

### Escenario 5: Cambiar estado de sugerencia (Administrador)
**Given** que el administrador visualiza una sugerencia  
**When** cambia el estado de la sugerencia  
**Then** el sistema debe guardar el nuevo estado  

---

### Escenario 6: Modificar sugerencia propia (Empresa)
**Given** que la empresa tiene una sugerencia creada por ella  
**When** edita la sugerencia y guarda  
**Then** el sistema debe actualizar la sugerencia correctamente  

---

### Escenario 7: Deshabilitar sugerencia propia (Empresa)
**Given** que la empresa tiene una sugerencia creada por ella  
**When** selecciona deshabilitar  
**Then** el sistema debe marcar la sugerencia como deshabilitada  