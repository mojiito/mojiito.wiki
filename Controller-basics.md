To start writing your logic your controller has to be created and setup correctly. Otherwise have a look at '[Create a Controller](https://github.com/thomaspink/mojito.js/wiki/Create-a-Controller). Your controller file should look like this:
```JavaScript
import Mojito from '../../../bower_components/mojito/lib/main';

export default class NavigationController extends Mojito.Controller {
}
```

#### Constructor
The contructor is a function which gets called immediately after the controller has been created. Insert a constructor function like that:

```JavaScript
export default class NavigationController extends Mojito.Controller {
  constructor(...args) {
    super(args);
    // some other code
  }
}
```
You should use the constructor function to do some initializing stuff, create/set variables, ...
Don't forget to call `super(args)` with its args to make sure the inheritance will work fine!

#### Variables
In classes you don't have to declare variables, just set it. You can set it like `this.foo = 1` but we recommend you to use the build in Getter & Setter functions so you can benefit from a lot of features like Observers, Computed Properties, Class Bindings and bullet proof get&set.

You can also see the new way in ES6 to define locale variables. No `var` keyword, instead you should use `let` and `const` ([Read more](https://babeljs.io/docs/learn-es2015/#let-const))
With `const` you define constants which never change in its lifecycle, `let` is the new `var` and defines a normal variable (can be changed).

**Reminder**: To store variables in your controller and get it use `this.set` and `this.get`! To get the most out of it and for all the benefits of using it this way, see the [Getter & Setter](https://github.com/thomaspink/mojito.js/wiki/Getter-&-Setter) chapter!

`...args` is called 'Rest' and is also a new feature in ES6. it makes the arguments array obsolete. ([See Rest](https://babeljs.io/docs/learn-es2015/#default-rest-spread)).

```JavaScript
export default class NavigationController extends Mojito.Controller {
  constructor(...args) {
    super(args);

    const hello = 'hello';
    let name = 'julian';

    this.set('foo', 1);
    this.set('bar', 2);
    this.set('foobar', this.get('foo') + this.get('bar')); // foobar = 3

    name = hello + ' '+ name + this.get('foobar');
    this.set('name', name); // hello julian3
  }
}
```
#### Parameters
In Mojito you also have the feature of applying/sending parameters (even complex) to your controller. You just have to set the `data-mojito-params` (or `data-params` if you are using shorthand syntax), with the parameter values separated by a comma, on your HTML Element where you have defined it:
```HTML
<nav data-mojito-controller="NavigationController" data-mojito-params="1,hello,true,[1,2],{a:true,b:test,c:[1,2]}">
  <ul>
    <li><a href="#">Link1</a></li>
    <li><a href="#">Link2</a></li>
    <li><a href="#">Link3</a></li>
    <li><a href="#">Link4</a></li>
  </ul>
</nav>
```
the parameters will then be parsed an applied to your constructor method so you can access them. Mojito will detect if a value is a number, string, boolean, array, or object and will parse it to this datatype (Mojito even parse complex objects).
```JavaScript
export default class NavigationController extends Mojito.Controller {
  constructor(myNumber, myString, myBoolean, myArray, myObject, ...args) {
    super(args);

    this.set('myNumber', myNumber); // 1
    this.set('myString', myString); // "hello"
    this.set('myBoolean', myBoolean); // true
    this.set('myArray', myArray); // [1,2]
    this.set('myObject', myObject); // {a:true, b: "test", c: [1,2]}

  }
}
```

#### Methods
To create methods just add `myMethod() {}` to your controller. You can call every method (except the constructor) by typing `this.myMethod()` like in basic JavaScript. Just add parameters to your methods if you want so. See the example below: 
```JavaScript
export default class NavigationController extends Mojito.Controller {
  constructor(...args) {
    super(args);

    this.set('foo', 1);
    this.set('bar', 2);

    this.method1();
  }

  method1() {
    console.log(this.get('foo')); // 1
    this.method2("hello"); // call method 2
  }

  method2(str) {
    console.log(str + ' ' +this.get('bar')); // hello 2
  }
}
```
#### $
In your controller methods you have a function/object callen `$` available. If you don't have jQuery installed, `this.$` will give you the HTML Element where the controller is applied to. Otherwise, if jQuery is installed, `this.$(youSelector)` is a function. If you leave mySelector empty like `this.$()` you will also get the HTML Element but as a jQuery object. Is mySelector set like `this.$('ul')` you Mojito will perform a `jQuery.find` call on the controller's HTML Element with this selector applied.

```JavaScript
export default class NavigationController extends Mojito.Controller {
  constructor(...args) {
    super(args);

    this.$(); // <nav data-mojito-controller="NavigationController">...</nav>
    this.$('ul') // <ul><li>...</ul>
  }
}
```
***

[&rarr; Next: Controller inheritance](https://github.com/thomaspink/mojito.js/wiki/Controller-inheritance)  
[&larr; Previous: Create a Controller](https://github.com/thomaspink/mojito.js/wiki/Create-a-Controller)