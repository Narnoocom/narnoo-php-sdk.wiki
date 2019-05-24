# Get bookable products

Returns a list of products that have been mapped to the reservation system assigned.

```php
<?php
include "vendor/autoload.php";
use Narnoo\Product\Product;

$token 		= "xxxxxxxxxxxxxxxxxx";
$request 	= new Product();
$request->setToken($token);
$param['operator']	= 73;
$param['page']	        = 1;
$param['total']	        = 25;
$data 		= $request->getBookableProducts( $param );


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```

1. Token owner must have previously connected with the operator to see a result.
2. Business needs to be mapped to the assigned reservation system.
3. The product needs to have been configured to your account via the assigned reservation system.