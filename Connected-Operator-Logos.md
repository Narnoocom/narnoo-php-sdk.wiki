# Get Logo Content

Calls to return connected operator's public logo media lists and details.

## Get logo data

```php
<?php
include "vendor/autoload.php";
use Narnoo\Operator\Operator;

$token 		= "xxxxxxxxxxxxxx";
$request 	= new Operator();
$request->setToken($token);
$operatorId     = 39;
$data 		= $request->getLogos( $operatorId );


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

## Get logo details

```php
<?php
include "vendor/autoload.php";
use Narnoo\Operator\Operator;

$token 		= "xxxxxxxxxxxxxx";
$request 	= new Media();
$request->setToken($token);
$operatorId     = 39;
$mediaId        = 1234343;
$data 		= $request->getLogoDetails( $mediaId,$operatorId );


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```
1. Token owner must have previously connected with the operator to see a result