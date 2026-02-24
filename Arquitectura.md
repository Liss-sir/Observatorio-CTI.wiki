## Arquitectura del Sistema Observatorio-CTI

El Observatorio-CTI está diseñado bajo una arquitectura MVC (Modelo – Vista – Controlador), lo que permite una separación clara de responsabilidades, facilita el mantenimiento del sistema y favorece su escalabilidad.

El sistema se ejecuta en entorno local, utilizando un servidor web con PHP y una base de datos relacional MySQL/MariaDB.

---

## Enfoque arquitectónico

La arquitectura del sistema se compone de las siguientes capas:

### Modelo

- Representa la lógica de datos del sistema.
- Gestiona el acceso a la base de datos.
- Define las entidades principales como usuarios, empresas, perfiles de trabajo, necesidades tecnológicas y clasificaciones.
- Garantiza la integridad y consistencia de la información.

### Vista

- Interfaz gráfica del sistema.
- Permite la interacción de los usuarios según su rol.
- Muestra formularios, tablas, paneles y estadísticas.
- Desarrollada con HTML, CSS, JavaScript y Tailwind CSS.

### Controlador

- Intermedia entre la vista y el modelo.
- Procesa las solicitudes del usuario.
- Aplica validaciones y reglas de negocio.
- Coordina la ejecución de las operaciones del sistema.

---

## Estructura de carpetas del proyecto

La organización del proyecto Observatorio-CTI está estructurada para separar configuración, lógica de negocio, vistas y recursos estáticos.

```
Observatorio-CTI
│
├── assets
│   └── css
│
├── config
│
├── node_modules
│
└── src
    │
    ├── assets
    │   ├── css
    │   ├── img
    │   └── js
    │      
    │
    ├── auth
    │
    ├── controllers
    │
    ├── includes
    │
    ├── models
    │
    └── view

```

La estructura del proyecto sigue el patrón Modelo–Vista–Controlador (MVC), permitiendo separar la lógica de negocio, los controladores, las vistas y los recursos estáticos.

La estructura del proyecto sigue el patrón Modelo–Vista–Controlador (MVC), permitiendo separar la lógica de negocio, los controladores, las vistas y los recursos estáticos, facilitando la mantenibilidad y escalabilidad del sistema.

---

## Diagrama de Clases

El diagrama de clases representa la estructura lógica del sistema y las relaciones entre las entidades principales.

Algunas de las entidades más relevantes son:

- Usuario
- Rol
- Empresa
- Perfil de Trabajo
- Necesidad Tecnológica
- Línea Tecnológica
- Tecnología Emergente

El diagrama permite comprender cómo se organizan las entidades y cómo interactúan entre sí dentro del sistema.

*(Aquí se inserta la imagen del diagrama de clases cuando esté disponible.)*

---

## Diagramas de Flujo del Sistema

El sistema presenta distintos comportamientos según el rol del usuario que accede a la plataforma.

Los diagramas de flujo describen el comportamiento general del sistema y el flujo de acciones por rol, incluyendo:

- Flujo del Administrador
- Flujo de la Empresa
- Flujo del Visitante
- Flujo de Loguin
- Flujo del Sistema

Estos diagramas permiten visualizar:

- Secuencia de acciones.
- Validaciones.
- Toma de decisiones.
- Estados del sistema.

*(Aquí se insertan las imágenes correspondientes a los diagramas de flujo.)*

---

## Consideraciones técnicas

- El sistema está preparado para manejar múltiples roles con permisos diferenciados.
- Todas las acciones relevantes deben cumplir con los criterios de aceptación definidos en las historias de usuario.
- La arquitectura facilita la incorporación de nuevos módulos o funcionalidades.
- El uso del patrón MVC permite mantener coherencia entre datos, lógica y presentación.
- La documentación en la Wiki debe mantenerse alineada con la implementación técnica.

La arquitectura definida garantiza que el Observatorio-CTI sea un sistema organizado, modular y alineado con los requerimientos funcionales establecidos.