# Search for businesses to connect with

You can search businesses to connect with. You can search via business name.

```php

<?php
include "vendor/autoload.php";
use Narnoo\Connect\Connect;

$token 		= "xxxxxxxxxxxxxxxxxx";
$request 	= new Connect();
$request->setToken($token);
$param['name']	= "Narnoo";
$data 		= $request->searchBusinesses( $param );


echo "<pre>";
print_r($data);
echo "</pre>";
?>

```