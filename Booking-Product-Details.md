# Get the bookable product details

This returns the **booking code** that are need to make availability or reservation calls.

```php

<?php
include "vendor/autoload.php";
use Narnoo\Booking\Booking;

$token 		= "";
$request 	= new Booking();
$request->setToken($token);
$operatorId	= 73;
$productId	= 12345678;
$data 		= $request->getProductBookingDetails( $operatorId,$productId );


echo "<pre>";
print_r($data);
echo "</pre>";
?>

```

1. Token owner must have previously connected with the operator to see a result