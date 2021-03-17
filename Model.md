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

## insert

Inserts a record.

Accepts the sql query with named arguments and An array of values with as many elements as there are bound parameters in the SQL statement being executed.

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





