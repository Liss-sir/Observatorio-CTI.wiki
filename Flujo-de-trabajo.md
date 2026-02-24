## Flujo de trabajo – Proyecto Observatorio-CTI

El desarrollo del Observatorio-CTI se organiza mediante un flujo de trabajo basado en ramas funcionales y principales, permitiendo el desarrollo modular del sistema, el control de versiones y la estabilidad del proyecto en cada fase.

---

## Repositorio

| Tipo | Ubicación | Propósito |
|------|-----------|-----------|
| Repositorio remoto | https://github.com/TU-USUARIO/Observatorio-CTI | Almacenar el código fuente, documentación y control de versiones del proyecto. |
| Repositorio local | Entorno local de cada integrante | Desarrollo, pruebas y validación de funcionalidades. |

---

## Estructura de ramas

El proyecto utiliza una estructura de ramas que separa claramente las versiones estables, el desarrollo general y los módulos funcionales del sistema.

---

## Ramas principales

| Rama | Descripción |
|------|-------------|
| main | Rama principal y versión estable del sistema. Contiene la versión validada y funcional del Observatorio-CTI. |
| fix | Rama utilizada para la corrección de errores grandes del sistema. |
| develop | Rama de integración donde se consolidan las nuevas funcionalidades antes de pasar a producción. |
| feature | Rama utilizada para el desarrollo de nuevas funcionalidades específicas asociadas a historias de usuario. |

---

## Consideraciones

- Cada historia de usuario puede asociarse a una rama feature específica.
- Las ramas feature deben integrarse primero en develop.
- La rama main solo debe contener versiones estables y validadas.
- Toda funcionalidad implementada debe cumplir con los criterios de aceptación definidos en las historias de usuario.