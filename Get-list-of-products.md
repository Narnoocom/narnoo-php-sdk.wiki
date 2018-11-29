# Get List Of Products

This call returns the list of products that belong to the **token** owner or any operator that the token owner is connected with.

## Connected Operator product list
To return the list of connected operator products you need to pass over the operator ID.

```php
<?php
include "vendor/autoload.php";
use Narnoo\Product\Product;

$token 		= "xxxxxxxxxxxxxxxxxxxx";
$request 	= new Product();
$request->setToken($token);
$param['operator']		= 73;
$data 		= $request->getProducts($param);


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```
1. Token owner must have previously connected with the operator to see a result

** Token owner's product list

By leaving out the $param['operator'] value the call will return the token owners products.

```php
<?php
include "vendor/autoload.php";
use Narnoo\Product\Product;

$token 		= "xxxxxxxxxxxxxxxxxxxx";
$request 	= new Product();
$request->setToken($token);
$data 		= $request->getProducts();


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```

>Only Operators have product listings

## Paging
Paging is provided for this API call

```php
$param['page']  = 1;
$param['total'] = 50; //Note a maximum of 50 records can be called at each request
```