# Middlewares

Middlewares are used to handle the flow of control after a request have been made to a route. They are special methods that can be set to execute before a route's main controller is executed. Middlewares can be set on application level and per route level. Middlewares are usefull for many operations like authorization,authentication and loging.

Middlewares methods are written using php's magic method `__invoke`. This is the function that will be executed when the middleware is called.

```php
// middlewares/SayHello.php
<?php

namespace app\middlewares;

use alvin\phpmvc\Controller;
use alvin\phpmvc\Request;
use alvin\phpmvc\Response;

class SayHello extends Controller {
	public function __invoke(Request $request, Response $response, $next) {
		 echo "Hello <br>";
		return $next(); // calls next function in the middleware stack
	}
}

```
`$next()` is the next function in the middleware stack, use this function to transfer the control to next middleware function.

Now we know how to write a middleware class, let's see how to register a middleware. As said before they are two ways to register a middleware,

 1. Application level
 2. Route level

## Application level

Application level middlewares are the middleware that get executed on every single request.

it is set using the `use` method on your `alvin\phpmvc\Applcation` object. An object of the middleware class is made using `new` and is passed to `use`.

```php
// index.php
<?php

include_once './vendor/autoload.php';

use alvin\phpmvc\Application;
use app\middlewares\sayHello;

$app = new Application(__DIR__);

$app->use(new sayHello());

$app->get('/',function (){
    return "world"; 
});

$app->run();

```

"Hello" will be printed on every route request.

## Route level

Middlewares can be set to run only for particular routes. These middlewares are set using `middleware()` method on your `alvin\phpmvc\Application` object.

```php
// middlewares/IsLogedIn.php

<?php

namespace app\middlewares;

use alvin\phpmvc\Controller;
use alvin\phpmvc\Request;
use alvin\phpmvc\Response;

class IsLogedIn extends Controller {
	public function __invoke(Request $request, Response $response, $next) {
		if ($this->getSession('userId')) {
			return $response->redirect('/');
		}
		return $next();
	}
}
```
The above middleware check if a user is already loged in using the `userId` in session, this middleware can be used to redirect an already loged in user to another page.

```php
// index.php
<?php

include_once './vendor/autoload.php';

use alvin\phpmvc\Application;
use app\middlewares\IsLogedIn;

$app = new Application(__DIR__);

$app->get('/login',fn ()=>"login success")->middleware(new IsLogedIn());

$app->run();

```



