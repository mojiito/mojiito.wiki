Mojito comes with `get` and `set` methods. Every class which inherits from Mojito's CoreObject (like Controllers) has this methods build in and you can use it like `this.get('myvar');` or `this.set('myvar', 1);`.  
You can also use Getter and Setter on your own Objects like `Mojito.get(obj, 'myvar');` or `Mojito.set(obj, 'myvar', 1);`.

#### Why should i use Getter & Setter?
Mojito's `get` and `set` functions have many benefits over the common way to do this operations, like: `obj.myvar`, `obj.myvar = 1`, `this.myvar` or `this.myvar = 1`:

**No more 'undefined'**   
If you want to get or set a variable the classic way it is possible to get an error if the variable or object is undefined. It's also difficult to do if statements. In most cases you need to do a typeof check before to be sure everything works fine:

```JavaScript
if(typeof obj !== 'undefined' && obj.myvar) {
  //somecode
}
```

With Mojito's built in `get` and `set` function you can be sure to everything will work and checked automatically. Examples:
```JavaScript
// if obj or myvar is undefined you will get null as a return
if(Mojito.get(obj, 'myvar')) {
  //somecode
}
```
In a controller:
```JavaScript
if(this.get('myvar')) {
  //somecode
  this.set('myvar', 2);
}
```
**Queueing**   
It is also possible to cue many properties so you can access or set parameters deep inside objects and you can be sure you will get the results :
```JavaScript
var obj = {
  a: {
    b: true
    c: {
      d: 5
    }
  }
}

console.log(Mojito.get(obj, 'a.b')); // true
console.log(Mojito.get(obj, 'a.c')); // { d: 5 }
console.log(Mojito.get(obj, 'a.d')); // null
console.log(Mojito.get(obj, 'a.c.d')); // 5
console.log(Mojito.get(obj, 'b.a')); // null
```

You can also use queueing on the set function:
```JavaScript
var obj = {}

Mojito.set(obj, 'a', false); // obj = { a: false }
console.log(Mojito.get(obj, 'a')); // false
console.log(Mojito.get(obj, 'a.b')); // null
Mojito.set(obj, 'b.c.d', 2); // obj = { b: { c: { d: 2 } } }
console.log(Mojito.get(obj, 'b.c.d')); // 2
```
Notice above: If you set nested variables, Mojito will create objects if they do not exist (like object 'b' and 'c')

**Observers, Computed properties, Bindings**   
Observers, Computed properties, Bindings are great features that ship with Mojito. They will be explained in the upcomming chapters.
To make sure they will work fine, Mojito needs to know when a variable changes (`set`) or is requested (`get`). If you are not using Getter and Setter, Mojito won't get notified and those features won't work!

***

[&rarr; Next: Actions inheritance](https://github.com/thomaspink/mojito.js/wiki/Actions)  
[&larr; Previous: Controller inheritance](https://github.com/thomaspink/mojito.js/wiki/Controller-inheritance)