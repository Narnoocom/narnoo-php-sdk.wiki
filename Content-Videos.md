# Get Content Videos

Calls to return video media lists and details.

## Get token owners video data

```php
<?php
include "vendor/autoload.php";
use Narnoo\Media\Media;

$token 		= "xxxxxxxxxxxxxx";
$request 	= new Media();
$request->setToken($token);
$data 		= $request->getVideos();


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

## Get token owners video details

```php
<?php
include "vendor/autoload.php";
use Narnoo\Media\Media;

$token 		= "xxxxxxxxxxxxxx";
$request 	= new Media();
$request->setToken($token);
$mediaId        = 1234343;
$data 		= $request->getVideoDetails( $mediaId );


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```
