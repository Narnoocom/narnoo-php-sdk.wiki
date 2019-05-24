# Get bookable businesses

Returns a list of businesses that have been successfully configured to work through the booking gateway.

```php
<?php
include "vendor/autoload.php";
use Narnoo\Connect\Connect;

$token 		= "xxxxxxxxxxxxxxxxxx";
$request 	= new Connect();
$request->setToken($token);
$operatorId	= 73;
$data 		= $request->getBookableBusinesses();


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```

1. Token owner must have previously connected with the operator to see a result
2. Business must be mapped to a reservation system
3. Busienss must be assigned to the reservation system