# HU007 – Gestión del Blog de Sugerencias

**Rol:** Administrador / Empresa  

---

## Descripción

Como usuario del sistema (Administrador o Empresa), quiero gestionar sugerencias en el blog del sistema para permitir participación, retroalimentación y control de estado de las publicaciones.

---

## Criterios de Aceptación

- El sistema debe contar con un blog de sugerencias.
- El administrador puede:
  - Escribir sugerencias.
  - Enviar sugerencias al blog.
  - Modificar las sugerencias enviadas.
  - Cambiar el estado de las sugerencias.
- La empresa puede:
  - Escribir sugerencias.
  - Enviar sugerencias al blog.
  - Modificar sus sugerencias enviadas.
  - Deshabilitar sus sugerencias enviadas.
- El sistema debe permitir cambiar el estado de las sugerencias.
- Los estados disponibles son:
  - Habilitado
  - Deshabilitado
- El sistema debe contar con una barra de filtrado por estado para el administrador.
- Las acciones realizadas deben registrarse en el historial del sistema.

---

## Escenarios (Given / When / Then)

### Escenario 1: Acceso al blog de sugerencias
**Given** que el usuario accede a la plataforma  
**When** ingresa al módulo del blog  
**Then** el sistema debe mostrar la interfaz del blog de sugerencias  

---

### Escenario 2: Escribir sugerencia
**Given** que el usuario está en el blog  
**When** redacta una sugerencia  
**Then** el sistema debe permitir guardarla  

---

### Escenario 3: Enviar sugerencia
**Given** que existe una sugerencia redactada  
**When** el usuario selecciona enviar  
**Then** el sistema debe registrar la sugerencia como enviada  

---

### Escenario 4: Modificar sugerencia
**Given** que el usuario tiene una sugerencia creada  
**When** edita la sugerencia y guarda  
**Then** el sistema debe actualizarla correctamente  

---

### Escenario 5: Cambiar estado de sugerencia (Administrador)
**Given** que el administrador visualiza una sugerencia  
**When** cambia su estado  
**Then** el sistema debe guardar el nuevo estado correctamente  

---

### Escenario 6: Filtrar sugerencias por estado
**Given** que el administrador accede al módulo del blog  
**When** aplica el filtro por estado  
**Then** el sistema debe mostrar únicamente las sugerencias que coinciden con el estado seleccionado  