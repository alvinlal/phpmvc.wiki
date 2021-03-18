# Environment variables

Environment variables are used to set app specific secrets such as api keys, database passwords, hash secret etc. You can store these variables in a file (usually in a .env file) and use the variables inside the app. phpmvc framework provides an  `alvin\phpmvc\Env` class to load these variables.

`Env` class's constructor accepts the path to the env file and you can call the `load` method on it to load the variables. All variables should be written in the format `key=value` in the env file.

```
//.env

foo=bar;

```

```php
//index.php

include_once './vendor/autoload.php';

use alvin\phpmvc\Env;

(new Env(__DIR__ . '/.env.dev'))->load();

$app = new Application(__DIR__)

$app->get('/env',funtion(){
       return getenv("foo"); // will return bar
});
```

## Database variables

Inorder to connect to an sql database , you need to provide necessary credentials like username, password etc in the env file. if you ever use an instance of model to connect to your database these variables must be initialised correctly.

The required key value pairs are : 

`DB_NAME` : name of your database
`DB_HOST` : host name of your database
`DB_USER` : database user
`DB_PASS` : database password
`DB_PORT` : database port
`ENV` : development

example file : 

```
//.env

DB_NAME=nblog
DB_HOST=mysql
DB_USER=alvin
DB_PASS=alvin123
DB_PORT=3306

ENV=production

```

:point_right: if no value is provided for ENV, development will be assumed.


:point_right: refer here to read more about error handling in different environments.
