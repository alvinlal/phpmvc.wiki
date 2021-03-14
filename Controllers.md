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


## The `alvin\phpmvc\Controller` class 

This class is used for providing major framework specific features for handling sessions, cookies, response etc. You can extend your controller class to `alvin\phpmvc\Controller` class to use this features. All methods are provided using single inheritance so they are available in child class's `$this`. Below is all the methods available and how to use them.



## render

Uses `alvin\phpmvc\View::render` for rendering a php file and returns its output.

`Arguments` : name of the php file to render and optional paramaters to pass into php file.


```php
// controllers/SiteController.php

<?php

namespace app\controllers;
use alvin\phpmvc\Controller;

class SiteController extends Controller {
	public function posts(Request $request,Response $response) {
		return $this->render('posts',['posts' => [
                                    
                                    ['id'=>1,'title'=>'hello world'],
                                    ['id'=>2,'title'=>'hello world again'],
                                    
                                    ]);
	}
}
```

:point_right: The name of the view passed in must be relative to view folder inside root application directory.

```php
// views/posts.php

<h1>All posts</h1>

<?php foreach ($posts as $post) { ?> // $posts is a passed in by SiteController::posts controller

     <h1><?=$post['title']</h1>

<?php } ?>

```


## setLayout

Uses `alvin\phpmvc\View::setLayout` for specifying a layout file for rendering views.

:point_right: By default, the name of the layout file is index

:point_right: The name of the layout passed in must be relative to view/layouts folder.

```php
// controllers/SiteController.php

<?php

namespace app\controllers;
use alvin\phpmvc\Controller;

class SiteController extends Controller {
	public function dashboard(Request $request,Response $response) {
		$this->setLayout('dashboard'); // sets view/layouts/dashboard as layout
                return $this->render('adminDashBoard');
	}
}
```

See here for more info on how to write a layout file.

## setSession

