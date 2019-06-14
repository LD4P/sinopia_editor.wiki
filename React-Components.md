## Overview
To support the generation of a dynamic user interface for catalogers to catalog resources, Sinopia uses a popular open-source Javascript library called [React][REACT] for generating user interfaces. The dynamic nature of the user interface comes about because the cataloger selects a `resourceTemplate` from the Sinopia Server that contains one or more `propertyTemplates` that defines the type, defaults, and constraints of the input user interface with the added complexity that a `propertyTemplate` can referencing other `resourceTemplates`. 

Besides creating editor specific [React][REACT] components, the Sinopia Editor codebase also uses a number of third-party modules that provide [React][REACT] components for specific uses in the user interface and to support app-level state management using [Redux][RDUX].

## Hierarchy and Composition of React Components
Sinopia's Linked Data Editor has a hierarchy of components with `<RootContainer>` being the top-level React component. The `RootContainer` imports the `<OffCanvas>` that is composed of two children, the `<OffCanvasMenu>` and the `<OffCanvasBody>` components all from the [react-offcampus](https://www.npmjs.com/package/react-offcanvas) module. This module provides the desired appearance and functionality for the **Help and Resources** portion of the user interface. The `<RootContainer>` also uses the [react-router-dom](https://reacttraining.com/react-router/) module that provides a `<BrowserRouter>` [React][REACT] component that has three routes; *homepage (default)*, *editor*, *templates*, *login*, *menu*, and *404* route for . These components are outlined in this image:

The `<OffCanvasBody>` contains another React component from the 
[react-router-dom](https://reacttraining.com/react-router/) third-party module that allows for the easy generation of
a single-page application `<BrowserRouter>` [React][REACT] component that matches specific URL patterns into 
multiple routes for base route `/` to the homepage, the `/editor` route to editor forms, a `/templates` route that
displays a list of available templates and to upload a new resource template. Other supporting routes include the
`/login` to allow the user to authenticate using AWS Cogntio, The `/menu` for the off-canvas help and resources 
page, and a *404* route for unmatched routes entered by the user.   
 
* [`<RootContainer>`](https://github.com/LD4P/sinopia_editor/blob/master/src/components/RootContainer.jsx)
  * [`<OffCanvasBody>`](https://www.npmjs.com/package/react-offcanvas#offcanvasbody)
    * [`<BrowserRouter>`](https://reacttraining.com/react-router/web/api/BrowserRouter)
      * [`<App>`](https://github.com/LD4P/sinopia_editor/blob/master/src/components/App.jsx)
  * [`<OffCanvasMenu>`](https://www.npmjs.com/package/react-offcanvas#offcanvasmenu)
    * [`<CanvasMenu>`](https://github.com/LD4P/sinopia_editor/blob/master/src/components/CanvasMenu.jsx)


On the Sinopia's homepage, the top level React Components are outlined in the following image when the 
**Help and Resources** is clicked and the `<OffCanvasMenu />` is displayed:

[[images/offcanvas-router.png|OffCanvas Body and Menu with BrowserRouter]]

The `<RootContainer>` also imports the `<App>` component that is a child of the `<BrowserRouter>` component.

### `<App>` and `<Header>` Components
The `<App>` component filters a route and maps an incoming route to these specific components:
* [`<HomePage>`](#homepage-component) 
  * [`<NewsPanel>`](#newspanel-component)
    * [`<NewsItem>`](#newsitem-component)
    * [`<LoginPanel>`](#loginpanel-component)
  * [`<DescPanel>`](#descpanel-component)
* [`<Editor>`](https://github.com/LD4P/sinopia_editor/wiki/React-Editor-Component)
  * [`<ResourceTemplate>`](https://github.com/LD4P/sinopia_editor/wiki/React-Editor-Component#resourcetemplate-component)
    * [`<ResourceTemplateForm>`](https://github.com/LD4P/sinopia_editor/wiki/React-Editor-Component#resourcetemplateform-component)
      * [`<PropertyPanel>`](https://github.com/LD4P/sinopia_editor/wiki/React-Editor-Component#propertypanel-component)
        * [`<InputLiteral>`](https://github.com/LD4P/sinopia_editor/wiki/React-Editor-Component#inputliteral-component)
        * [`<InputListLOC>`](https://github.com/LD4P/sinopia_editor/wiki/React-Editor-Component#inputlistloc-component)
        * [`<InputLookupQA>`](https://github.com/LD4P/sinopia_editor/wiki/React-Editor-Component#inputlookupqa-component)
        * [`<PropertyResourceTemplate>`](https://github.com/LD4P/sinopia_editor/wiki/React-Editor-Component#propertyresourcetemplate)
          * [`<PropertyTemplateOutline>`](https://github.com/LD4P/sinopia_editor/wiki/React-Editor-Component#propertytemplateoutline)
            * [`<InputLiteral>`](https://github.com/LD4P/sinopia_editor/wiki/React-Editor-Component#inputliteral-component)
            * [`<InputListLOC>`](https://github.com/LD4P/sinopia_editor/wiki/React-Editor-Component#inputlistloc-component)
            * [`<InputLookupQA>`](https://github.com/LD4P/sinopia_editor/wiki/React-Editor-Component#inputlookupqa-component)
            * [`<PropertyTemplateOutline>`](https://github.com/LD4P/sinopia_editor/wiki/React-Editor-Component#propertytemplateoutline)
* [`<ImportResourceTemplate>`](https://github.com/LD4P/sinopia_editor/wiki/React-ImportResourceTemplate-Component)

* [`<Login>`](#login-canvasmenu-and-fourohfour-components)
* [`<CanvasMenu>`](#login-canvasmenu-and-fourohfour-components)
* [`<FourOhFour>`](#login-canvasmenu-and-fourohfour-components)

The `<App>` component also contains the `<Footer>`. 

### `<HomePage>` Component
[[images/homepage-footer.png|HomePage and Footer Components]]

#### `<NewsPanel>` Component
The  `<NewsPanel>` Component contains the `<NewsItem>`, `<LoginPanel>` , and `<DescPanel>` Components. 
##### `<NewsItem>` Component
The `<NewsItem>` Component is updated manually by the product owner and a pull request is generated on the Sinopia Editor
repository.
##### `<LoginPanel>` Component

#### `<DescPanel>` Component
The `<DescPanel>` Component contains a short description of the Sinopia project. 

### `<Login>`, `<CanvasMenu>`, and `<FourOhFour>` Components
The `<Login>` route displays a message and then redirects to a specific AWS Cognito instance login page.

[RDUX]: https://redux.js.org/
[REACT]: https://reactjs.org/