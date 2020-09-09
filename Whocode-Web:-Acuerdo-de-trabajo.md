04/SEP/2020

# Acuerdo de trabajo
Toda documentación de trabajo para el proyecto debe ser escrito en español. 
Todo código debe ser escrito en inglés.

Forma de trabajo:
- Revisión paulatino(3 dias) de issues. 

## Ramas:  
- Para el nombramiento de las ramas, se tomar como nombre predefinido:   
  - feature: agregar alguna funcionalidad
  - fix: reparar un error. 
  - setup: instalación y configuración
- Nombramientos:  
  - Para crear una rama de trabajo, se parte desde development. Ejemplo: development -> sperez/issue-90 
(inicialmente)
  - Para unir rama a development tiene que contener: un titulo, una description, 2 reviews como minimo, opcional code review si mismo(utilizar un pull request draft para hacer code owner).
  - Para unir development a stage por lo menos 3 reviews. 
  - Para unir stage a main, cualquier de los maintainers. 

## Tecnologias. 

**Principales:**  
React  
Gatsby

**linters:**

prettier(definicion)  
eslint-base-Airbnb (definicion)  
stylelint  
editorconfig(definicion)  
husky 
- pre-commit: prettier & eslint
- pre-push: jest
- post-push: gatsby build

**UI-Testing:** Storybook

**CSS:** styled-component + styled-system 

**Testing:** Jest + react testing library 

**CI:** Github Actions

**CD:** Amplify

**Consumir data:** apollo 

**Form:** no definido.

