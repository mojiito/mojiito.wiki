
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
| application | `[[application]]="app"` | `data-application="name"` |
| controller | `[[controller]]="name"` | `data-controller="name"` |
| action | `(click)="fn(ctrlVar, #lclVar)"` | `data-on-click="fn(ctrlVar, #lclVar)"` |
| component | `<my-component>` | `<div data-component="my-component"></div>` |
| class-binding | `class="btn [isDisabled:disabled:enabled] btn-primary"` | `data-bind-class="var:trueClass?:falseClass?"` |
| binding attribute | `[disabled]="var"` | `data-bind-disabled="var"` |
| binding input (one-way) | `<input [value]="var">` | `data-bind-value="var"` |
| binding input(two-way) | `<input [(value)]="var">` | `data-bind-value="var"` |
***

# mojito-cli

* Typescript build
* Tests
* Generators & Blueprints
* Release & Version logic
* wiki/documentation