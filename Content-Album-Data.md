# Get Album Content

Calls to return album lists and album image details.

## Get token owners album list

```php
<?php
include "vendor/autoload.php";
use Narnoo\Media\Media;

$token 		= "xxxxxxxxxxxxxx";
$request 	= new Media();
$request->setToken($token);
$data 		= $request->getAlbums();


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

## Get token owners album images

```php
<?php
include "vendor/autoload.php";
use Narnoo\Media\Media;

$token 		= "xxxxxxxxxxxxxx";
$request 	= new Media();
$request->setToken($token);
$albumId        = 1234343;
$data 		= $request->getAlbumImages( $albumId );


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