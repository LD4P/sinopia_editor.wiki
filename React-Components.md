## Overview
To support the generation of a dynamic user interface for catalogers to catalog resources, Sinopia uses [React](https://reactjs.org/), a popular open-source Javascript library for generating user interfaces. The dynamic nature of the user interface comes about because the cataloger selects a `resourceTemplate` from the Sinopia Server that contains one or more `propertyTemplate` that defines the type, defaults, and constraints of input user interface with the added complexity that a `propertyTemplate` can referencing another `resourceTemplate`. 

