Actions are defined on a HTML Element and specify a method on a controller which gets called if the user interacts with it (e.g. click, change, ...)

#### Add Actions
Actions are applied by adding a `data-mojito-action` (or `data-action` if you use shorthand syntax) attribute to your HTML Element. In this attribute you have to define the controller and method, separated by a `.`, which will be called:

```HTML
<button data-mojito-action="NavigationController.show">show Menu</button>
```

Your Controller now has to implement this show method
```JavaScript
export default class NavigationController extends Mojito.Controller {
  show() {
    // some logic like:
    this.set('isOpen', true);
  }
}
```
#### Events
By adding a `data-mojito-event` (or `data-event` if you use shorthand syntax) attribute you are able to define the events when the action fires. You can use all the event types JavaScript supports. It is also possible to set multible events. To do that insert all the events separated by a space. If you don't apply an event attribute, Mojito will use `click`.

```HTML
<button data-mojito-action="NavigationController.show" data-mojito-event="click touchstart">show Menu</button>
```

```HTML
<form data-mojito-action="FormController.sendMessage" data-mojito-event="submit">...</form>
```
#### Params
It is also possible to apply parameters to your action. Just add the `data-mojito-params` (or `data-params` if you use shorthand syntax) attribute the same way you did it in the [Parameters section in Controller basics](https://github.com/thomaspink/mojito.js/wiki/Controller-basics#parameters)

```HTML
<button data-mojito-action="NavigationController.show" data-mojito-params="true">show Menu</button>
```
```JavaScript
export default class NavigationController extends Mojito.Controller {
  show(isOpen) {
    // some logic like:
    this.set('isOpen', !!isOpen);
  }
}
```
***

[&rarr; Next: Observer inheritance](https://github.com/thomaspink/mojito.js/wiki/Observer)  
[&larr; Previous: Getter & Setter](https://github.com/thomaspink/mojito.js/wiki/Getter-&-Setter)