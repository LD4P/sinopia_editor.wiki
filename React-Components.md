## Overview
To support the generation of a dynamic user interface for catalogers to catalog resources, Sinopia uses [React][REACT], a popular open-source Javascript library for generating user interfaces. The dynamic nature of the user interface comes about because the cataloger selects a `resourceTemplate` from the Sinopia Server that contains one or more `propertyTemplates` that defines the type, defaults, and constraints of the input user interface with the added complexity that a `propertyTemplate` can referencing other `resourceTemplates`. Besides creating editor specific [React][REACT] components, the Sinopia Editor codebase also uses a number of third-party modules that provide special [React][REACT] components for specific uses in the user interface and to support app-level state management using [Redux][RDUX].

## Hierarchy and Composition of React Components
Sinopia's Linked Data Editor has a hierarchy of components with `RootContainer` being the top-level React component. The 


[RDUX]: https://redux.js.org/
[REACT]: https://reactjs.org/