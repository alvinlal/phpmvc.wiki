# Request object

Every controller and middleware is passed an instance of `alvinlal\phpmvc\Request`. This object contains some usefull methods for handling request data such as form data,cookie etc.

## getMethod

Returns current http request method

```php
// controllers/SiteController.php

<?php

namespace app\controllers;
use alvin\phpmvc\Controller;

class SiteController extends Controller {
	public function index(Request $request,Response $response) {
		$method = $request->getMethod();
                return "current http request method is $method";
	}
}
```

## getBody

Returns html form body

:point_right: Note that csrf token and multipart/formdata files are not returned from this method, use `input()` method for that.

```php
// controllers/SiteController.php

<?php

namespace app\controllers;
use alvin\phpmvc\Controller;

class SiteController extends Controller {
	public function index(Request $request,Response $response) {
		$method = $request->getMethod();
                return "current http request method is $method";
	}
}
```

## input

Returns a particular value from `$_POST` or `$_GET` superglobals, these also include csrf token and multipart/formdata contraire to `getBody()`.

## query

Returns a query parameter with a particular key.

```php
// controllers/SiteController.php

<?php

namespace app\controllers;
use alvin\phpmvc\Controller;

class SiteController extends Controller {
	public function index(Request $request,Response $response) {
		$age=$request->query('age'); 
                 return "your age is $age"; 
	}
}
```

The above code returns 19 when the url is /?age=19

:point_right: This method returns false if passed in key is not present in query string

## getCookie

Returns a paricular cookie value.

```php
// controllers/SiteController.php

<?php

namespace app\controllers;
use alvin\phpmvc\Controller;

class SiteController extends Controller {
	public function login(Request $request,Response $response) {
		if(!$request->getCookie('csrfToken')){
                  return "Invalid csrf token";
                }
                 return "login succes";
 	}
}
```
:point_right: This method returns null if cookie is not found.

## body

Returns json body as php object

:point_right: Content-Type should be application/json while posting json.

`Arguments` :- 
            
          1.associative:- When true, JSON objects will be returned as associative arrays; when false, JSON objects will be returned as 
                          objects,default value is true.
          2.flags:- See [here](https://www.php.net/manual/en/json.constants.php) for all available flags. default is 0.

          3.depth:- Maximum nesting depth of the structure being decoded. default is 512.

```php
// controllers/SiteController.php

<?php

namespace app\controllers;
use alvin\phpmvc\Controller;

class SiteController extends Controller {
	public function json(Request $request,Response $response) {
		$jsonObj=$request->body();
                 return "name is $jsonObj['name']";
 	}
}
```

