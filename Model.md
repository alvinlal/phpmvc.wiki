# Model

Models are ways to interactive with your database. This framework provides a base model class that contains many methods for interacting with your database easily. You can extend your own model to use this base model to inherit those methods. 

:point_right: All sql statements are converted into prepared statements by the method , no need to prepare additionaly.

```php

//models/User.php

<?php

namespace app\models;
use alvin\phpmvc\Model;

class User extends Model {
        // .....
}


```

All available db methods are given below.

## beginTransaction

Starts an sql transaction.

`this->beginTransaction()`

## commit

Commits an sql transaction.

`this->commit()`

## rollback

Rollbacks an sql transaction.

`this->rollback()`

## insert

Inserts a record.

Accepts the sql query with named arguments and An array of values with as many elements as there are bound parameters in the SQL statement being executed.

Returns true on success or false on failure.

```php

//models/User.php

<?php

namespace app\models;
use alvin\phpmvc\Model;

class User extends Model {
        public function add(){
            $this->beginTransaction();
            $this->insert('INSERT INTO posts VALUES(:title,:id)',['title'=>'hello world','id'=1]);
         }
}
```

## select

Selects multiple records

Accepts the sql query with named arguments and An array of values with as many elements as there are bound parameters in the SQL statement being executed.

Returns array of records

```php

//models/User.php

<?php

namespace app\models;
use alvin\phpmvc\Model;

class User extends Model {
        public function posts(){
            return $this->select("SELECT * FROM posts");
         }
}
```

## selectOne

Selects a single record.

Accepts the sql query with named arguments and An array of values with as many elements as there are bound parameters in the SQL statement being executed.

Returns a object of single record.

```php

//models/User.php

<?php

namespace app\models;
use alvin\phpmvc\Model;

class User extends Model {
        public function post(){
            return $this->selectOne("SELECT * FROM posts WHERE id = :id",['id'=>2]);
         }
}
```

## delete

Deletes a record.

Accepts the sql query with named arguments and An array of values with as many elements as there are bound parameters in the SQL statement being executed.

Returns true on success or false on failure.

```php

//models/User.php

<?php

namespace app\models;
use alvin\phpmvc\Model;

class User extends Model {
        public function deletePost(){
            return $this->delete("DELETE FROM posts WHERE id = :id",['id'=>2]);
         }
}
```

## exists

Check if a particular record exists

Accepts the sql query with named arguments and An array of values with as many elements as there are bound parameters in the SQL statement being executed.

Returns true if exists or false if not.

```php

//models/User.php

<?php

namespace app\models;
use alvin\phpmvc\Model;

class User extends Model {
        public function existPost(){
            return $this->exists("DELETE FROM posts WHERE id = :id",['id'=>2]);
         }
}
```
## upload

stores a file to the server.

Takes uploadpath and filename as arguments

```php

//models/User.php

<?php

namespace app\models;
use alvin\phpmvc\Model;

class User extends Model {
        public function upload(){
            return $this->upload(__DIR__.'/uploads,'image');
         }
}
```






