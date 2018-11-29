# Get an operator business listing information

This call returns a detailed list on the supplier. 
1. Copy
2. Media
3. Social Data
4. Features

## Get a connected operator listing details

To return the list of connected operator products you need to pass over the operator ID.

```php
<?php
include "vendor/autoload.php";
use Narnoo\Business\Business;

$token 		= "xxxxxxxxxxxxxxxxxxx";
$request 	= new Business();
$request->setToken($token);
$operatorId	= 39;
$data 		= $request->getListing( $operatorId );


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```
1. Token owner must have previously connected with the operator to see a result

## Get a token owner's listing details

By leaving out the $operatorId value the call will return the token owners products.

```php
<?php
include "vendor/autoload.php";
use Narnoo\Business\Business;

$token 		= "xxxxxxxxxxxxxxxxxxx";
$request 	= new Business();
$request->setToken($token);
$data 		= $request->getListing( );


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```
