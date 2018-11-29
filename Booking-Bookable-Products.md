# Get bookable products

Returns a list of products that have been mapped to at least one booking reservation system.

```php
<?php
include "vendor/autoload.php";
use Narnoo\Booking\Booking;

$token 		= "xxxxxxxxxxxxxxxxxx";
$request 	= new Booking();
$request->setToken($token);
$operatorId	= 73;
$data 		= $request->getBookableProducts( $operatorId );


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```

1. Token owner must have previously connected with the operator to see a result