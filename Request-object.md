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