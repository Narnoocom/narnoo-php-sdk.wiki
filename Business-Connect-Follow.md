# Begin following a business

Before being able to interact with a business the token owner must add the business to it's connect list.

```php

<?php
include "vendor/autoload.php";
use Narnoo\Connect\Connect;

$token 		= "xxxxxxxxxxxxxxx";
$request 	= new Connect();
$request->setToken($token);
$param['type']	= "operator";
$param['id']	= 73;
$data 		= $request->followBusiness( $param );


echo "<pre>";
print_r($data);
echo "</pre>";
?>

```