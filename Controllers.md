# Controllers

Controllers are functions that decide what to do when a client requests a particular url.

There are two methods by which you can write a controller.

## As a anonymous function

```php
$app->get('/',function (Request $request,Response $response){
    return "hello world";
});
```
## As a class method

```php
//index.php

<?php

include_once './vendor/autoload.php';

use alvin\phpmvc\Application;
use app\controllers\SiteController;

$app = new Application(__DIR__);

$app->get('/',[SiteController::class,'index']); 

$app->run();
```

```php
// controllers/SiteController.php

<?php

namespace app\controllers;
use alvin\phpmvc\Controller;

class SiteController extends Controller {
	public function index(Request $request,Response $response) {
		return "hello world";
	}
}
```

Whatever the method `index` of `SiteController` returns will be returned to the client.

You can extend your controllers to use `alvin\phpmvc\Controller` for many additional functionalities which can be seen here.

:point_right: All controller functions are passed a `alvin\phpmvc\Request` object , `alvin\phpmvc\Response` object and route parameters respectively.
