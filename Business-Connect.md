# Get a list of connected businesses

Get a list of businesses which the token owner is following.

> These are the businesses that the token owner can interact it.

```php
<?php
include "vendor/autoload.php";
use Narnoo\Connect\Connect;

$token 		= "xxxxxxxxxxxxxxxx";
$request 	= new Connect();
$request->setToken($token);
$data 		= $request->getFollowing();


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```

## Paging
Paging is provided for this API call

```php
$param['page']  = 1;
$param['total'] = 50; //Note a maximum of 50 records can be called at each request
```