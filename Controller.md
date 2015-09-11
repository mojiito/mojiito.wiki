Mojito Controller are the central part in your Mojito application. A controller is a [JavaScript Class](https://babeljs.io/docs/learn-es2015/#classes) which has the Display- and Businesslogic for a specific part in your Website/Dom. A controller should be bound to and is responsible for one ore multible HTML Elements.

## Create a new Controller

If you want to create a new controller for example a navigation add a new file to your controllers folder called `NavigationController.js`. The naming of your controller is completely up to you but for better readability we suggest to name your controller and the corresponding file by the name of your controller written in CamelCase followed by the word `Controller` like `SliderController`, `FooBarController`, and so on.   
We also suggest to write the first letter uppercase because this is the common way to define a class.   
Now you should have a file structure like that:
```
| scripts  
| -- main.js  
| -- mojitoSetup.js  
| -- controllers  
| -- -- NavigationController.js  
```

After that open the file and start writing code ;) First of all import Mojito into your Controller file:
```JavaScript
import Mojito from '../../../bower_components/mojito/lib/main';
```

Now define the controller class and export it so Mojito can use it. You also need to extend your Controller by the build in Mojito Controller so it has all the needed and helpful logic and functions.
```JavaScript
export default class NavigationController extends Mojito.Controller {
}
```
This is the most simple Controller you can write. Your Controller should now look like this:
```JavaScript
import Mojito from '../../../bower_components/mojito/lib/main';

export default class NavigationController extends Mojito.Controller {
}
```
#### Register your controller
To make Mojito now your newly written controller we have to register it. To do that open your mojitoSetup.js file and append the following code:
```JavaScript
import NavigationController from './controllers/NavigationController';
Mojito.registerController('NavigationController', NavigationController);
```
The first line imports your controller you have just written and exported. The second one registers a new Controller in Mojito, so the framework knows about it and can do the magic ;).  
`Mojito.registerController` takes two arguments - the first one is the name of the controller, the second on is the Class object.