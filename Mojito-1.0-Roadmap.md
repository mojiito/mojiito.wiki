
# mojito

### Modules
* (Controller)
* Components
* Services

### Features
* Actions
* Observer/Observables
* Computed Properties
* Bindings …
  * … for Attributes
  * … for CSS-Classes
  * … for input fields, textarea, selectboxes, ...
  * … for html content (templates)

### Technologies
* Typescript
* WebWorker support
* Template Engine for Components (e.g. HTMLBars, Handlebars, ...)
* RxJS
* jsdoc documentation
* wiki/documentation

## Template engine

| type | template definition | wai definition |
| -----|----------------|-----------|
| application | | `[data-application="name"]` |
| controller | | `[data-controller="name"]` |
| action | `(click)="fnName"` | `[data-onClick="fnName"]` |
| action event | | `[data-event="name"]` |
| action parameter | | `[data-action-params="params"]` |
| component | `<my-component>` | `<div data-component="my-component"></div>` |
***

# mojito-cli

* Typescript build
* Tests
* Generators & Blueprints
* Release & Version logic
* wiki/documentation