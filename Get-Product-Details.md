# Get Product Details

## Get Connected Operator Product Details

```php
<?php
include "vendor/autoload.php";
use Narnoo\Product\Product;

$token 		= "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwczpcL1wvYXBpcy5uYXJub28uY29tXC8iLCJpYXQiOjE1MzMxODUyMjAsImV4cCI6MTU2NDcyMTIyMCwiaWQiOiIzOSIsInR5cGUiOjF9.BjhEa4P4Z7hCwI2J0sowSgZk-QedqG38-l48itvyyZ8";
$request 	= new Product();
$request->setToken($token);
$productId 	= 90696290;
$operatorId     = 73
$data 		= $request->getProductDetails( $productId,$operatorId );


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```
## Get Token Owner's Product Details
```php
<?php
include "vendor/autoload.php";
use Narnoo\Product\Product;

$token 		= "xxxxxxxxxxxxxxx";
$request 	= new Product();
$request->setToken($token);
$productId 	= 90696290;
$data 		= $request->getProductDetails( $productId );


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```