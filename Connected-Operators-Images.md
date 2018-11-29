# Get Connected Operator's Image Content

Calls to return the connected operator's public image media lists and details.

## Get image list

```php
<?php
include "vendor/autoload.php";
use Narnoo\Operator\Operator;

$token 		= "xxxxxxxxxxxxxx";
$request 	= new Operator();
$request->setToken($token);
$operatorId     = 39;
$data 		= $request->getImages( $operatorId );


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```

## Paging
Paging is provided for this API call

```php
$param['page']  = 1;
$param['total'] = 50; //Note a maximum of 50 records can be called at each request
```

## Get image details

```php
<?php
include "vendor/autoload.php";
use Narnoo\Operator\Operator;

$token 		= "xxxxxxxxxxxxxx";
$request 	= new Media();
$request->setToken($token);
$operatorId     = 39;
$imageId        = 1234343;
$data 		= $request->getImageDetails( $operatorId,$imageId );


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```