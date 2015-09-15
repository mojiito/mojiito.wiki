With Mojito and ES6 it is possible to inherit controllers. Have a look at the following example:   
 
*NavigationController*
```JavaScript
import Mojito from '../../../bower_components/mojito/lib/main';

export default class NavigationController extends Mojito.Controller {
  constructor(...args) {
    super(args);
  }
}
```

*SubNavigationController*
```JavaScript
import NavigationController from 'NavigationController';

export default class SubNavigationController extends NavigationController {
  constructor(...args) {
    super(args);
  }
}
```