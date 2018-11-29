# Get the product pricing option data.

This call returns pricing options and relevant fields required to make a call or display product data.

```php

<?php
include "vendor/autoload.php";
use Narnoo\Booking\Booking;

$token 		= "";
$request 	= new Booking();
$request->setToken($token);
$operatorId	= 73;
$productId	= 12345678;
$bookingCode    = "RZ:1234";
$data 		= $request->getBookingDetails( $operatorId,$productId,$bookingCode );


echo "<pre>";
print_r($data);
echo "</pre>";
?>

```
1. Token owner must have previously connected with the operator to see a result