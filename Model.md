# Model

Models are ways to interactive with your database. This framework provides a base model class that contains many methods for interacting with your database easily. You can extend your own model to use this base model to inherit those methods. 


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

## lastInsertId

Returns id of lastly inserted record.

```php

//models/User.php

<?php

namespace app\models;
use alvin\phpmvc\Model;

class User extends Model {
        // .}




```





