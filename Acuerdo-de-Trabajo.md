Toda documentación de trabajo para el proyecto debe ser escrito en español. Todo código debe ser escrito en inglés.

## Issues

### Forma de Trabajo

 - Revisión paulatina (3 dias) de issues. 

## Ramas

### Convención del nombre
Debe coincidir con las siguientes convenciones:

 - Debe iniciar con el proposito del cambio,
   - `feature`: nueva funcionalidad
   - `fix`: resuelve un problema
   - `setup`: instalación y/o configuración

 - Debe finalizar con el número del issue,
   - Ejemplos, `feature/issue-90` or `fix/issue-91` 

### Creación y proceso de fusión

 - Primero que todo, todos las ramas deben tomar `development` como punto inicial.
 - Para unir la rama a `development`, un **pull request** debe ser abierto con lo siguiente:
   1. **Título**, pudiera tener el número del issue.
   2. **Descripción**, debe ser una descripción detallada de los cambios, no solo los **commit messages**.
   3. **2 Revisores**, para revisar el código.
   4. _Opcional_, puedes abrir un **pull request** como **draft** para ti mismo, para hacer un revisión de código personal antes de publicarlo.
 - Para unir de `development` a `stage`,
   1. **3 Revisores** deben aprobar el cambio.
 - Para unir de `stage` a `main`,
   1. Cualquier **mantenedor** puede aplicar dicho cambio en este punto.

## Tecnologías

### Principales
 - [React](https://es.reactjs.org/)
 - [Gatsby](https://www.gatsbyjs.com/) 

### Manejador de estado
 - [Apollo](https://www.apollographql.com/docs/react/)

### Estilos
 - [Styled components](https://styled-components.com/)
 - [Styled system](https://styled-system.com/)

### Analizadores de código estático
 - [Prettier](https://prettier.io/)
 - [Airbnb - ESLint](https://www.npmjs.com/package/eslint-config-airbnb)
 - [Stylelint](https://stylelint.io/)  

### Git Hooks
 - [Husky](https://www.npmjs.com/package/husky)
 
#### Reglas
 - **pre-commit**: prettier & eslint
 - **pre-push**: jest
 - **post-push**: gatsby build

### Pruebas
 - [Storybook](https://storybook.js.org/)
 - [Jest](https://jestjs.io/)
 - [React testing library](https://testing-library.com/docs/react-testing-library/intro)

### Integración continua y despliegue continuo
 - [Github Actions](https://github.com/features/actions)
 - [Amplify](https://aws.amazon.com/amplify/)

### Varios 
 - [EditorConfig](https://editorconfig.org/)
