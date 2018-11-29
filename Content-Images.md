# Get Image Content

Calls to return image media lists and details.

## Get token owners image data

```php
<?php
include "vendor/autoload.php";
use Narnoo\Media\Media;

$token 		= "xxxxxxxxxxxxxx";
$request 	= new Media();
$request->setToken($token);
$data 		= $request->getImages();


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

## Get token owners image details

```php
<?php
include "vendor/autoload.php";
use Narnoo\Media\Media;

$token 		= "xxxxxxxxxxxxxx";
$request 	= new Media();
$request->setToken($token);
$imageId        = 1234343;
$data 		= $request->getImageDetails( $imageId );


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```
