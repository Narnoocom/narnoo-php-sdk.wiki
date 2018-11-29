# Get Product Details

You can return the details for the token owner or an operators product using the following calls

## Get Connected Operator Product Details

To return the list of connected operator products you need to pass over the product ID and the operator ID.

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
1. Token owner must have previously connected with the operator to see a result

## Get Token Owner's Product Details

By leaving out the operatorId value the call will return the token owners products.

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