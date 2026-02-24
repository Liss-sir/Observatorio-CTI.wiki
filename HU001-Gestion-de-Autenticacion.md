# HU001 – Gestión de Autenticación

**Rol:** Administrador / Empresa  

---

## Descripción

Como usuario (Administrador o Empresa), quiero registrarme, iniciar sesión, recuperar contraseña y cerrar sesión para gestionar mi acceso de forma segura.

---

## Criterios de Aceptación

- El sistema debe permitir el registro con los campos definidos (Nombre de empresa, correo, razón social, datos de contacto, tipo y número de documento, contraseña).
- El sistema debe verificar el correo enviando un mensaje de validación.
- El sistema debe permitir iniciar sesión con correo y contraseña.
- El sistema debe permitir recuperación de contraseña mediante correo.
- El sistema debe enviar un código de verificación para recuperación.
- El sistema debe permitir restablecer la contraseña.
- El sistema debe permitir cerrar sesión.

---

## Escenarios (Given / When / Then)

### Escenario 1: Registro exitoso
**Given** que el usuario está en la página de registro  
**When** ingresa todos los datos obligatorios correctamente  
**Then** el sistema debe crear la cuenta en estado pendiente de verificación  

---

### Escenario 2: Registro con correo inválido
**Given** que el usuario está en el formulario de registro  
**When** ingresa un correo con formato inválido  
**Then** el sistema debe mostrar un mensaje de error  

---

### Escenario 3: Verificación de correo
**Given** que el usuario completó el registro  
**When** el sistema envía el mensaje de verificación  
**Then** la cuenta no debe activarse hasta confirmar el correo  

---

### Escenario 4: Inicio de sesión exitoso
**Given** que el usuario tiene una cuenta verificada  
**When** ingresa correo y contraseña correctos  
**Then** el sistema debe permitir el acceso  

---

### Escenario 5: Inicio de sesión fallido
**Given** que el usuario ingresa credenciales incorrectas  
**When** intenta iniciar sesión  
**Then** el sistema debe mostrar un mensaje de error  

---

### Escenario 6: Recuperación de contraseña
**Given** que el usuario olvidó su contraseña  
**When** ingresa su correo registrado  
**Then** el sistema debe enviar un código de verificación  

---

### Escenario 7: Restablecimiento de contraseña
**Given** que el usuario recibe el código de verificación  
**When** ingresa el código correcto y define nueva contraseña  
**Then** el sistema debe actualizar la contraseña  

---

### Escenario 8: Cierre de sesión
**Given** que el usuario tiene sesión activa  
**When** selecciona la opción cerrar sesión  
**Then** el sistema debe finalizar la sesión y redirigir a la página pública  