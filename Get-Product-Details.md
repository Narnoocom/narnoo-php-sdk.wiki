# Get Product Details

You can return the details for the token owner or an operators product using the following calls

## Get Connected Operator Product Details

```php
<?php
include "vendor/autoload.php";
use Narnoo\Product\Product;

$token 		= "xxxxxxxxxxxxxxx";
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
$productId 	= 2598746;
$data 		= $request->getProductDetails( $productId );


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```