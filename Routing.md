# Routing

Routing refers to how an application’s endpoints (URIs) respond to client requests.You define
routing using methods of the ```alvin\phpmvc\Application``` object that correspond to HTTP methods.

The following code is an example of a very basic route.

```php
include_once './vendor/autoload.php';

use alvin\phpmvc\Application;

$app = new Application(__DIR__); // root directoy path must be provided

// respond with "hello world" when a GET request is made to the homepage
$app->get('/',function (){
    return "handling get request";
});

$app->post('/post',function (){
    return "handling post request";
});

$app->run();
```

> Only GET and POST methods is supported now, other methods like UPDATE,
> DELETE,PUT will be included in future update.

