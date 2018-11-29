# Find businesses to connect with

The token owner can find businesses to connect with. There are a number of ways to perform this.

## Find businesses

The following returns a list of businesses in Alphabetical order

```php
<?php
include "vendor/autoload.php";
use Narnoo\Connect\Connect;

$token 		= "xxxxxxxxxxxxxxx";
$request 	= new Connect();
$request->setToken($token);
$data 		= $request->findBusinesses();


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```

### Return by latitude and longitude

Businesses list can be returned based on a latitude and longitude

```php
<?php
include "vendor/autoload.php";
use Narnoo\Connect\Connect;

$token 		= "xxxxxxxxxxxxxxx";
$request 	= new Connect();
$request->setToken($token);
$loc['latitude']  = '167';
$loc['longitude'] = '-16';
$value['page']     = 1;
$value['total']    = 50;
$data 		= $request->findBusinesses($value,$loc);


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```


## Paging
Paging is provided for these API call

```php
$param['page']  = 1;
$param['total'] = 50; //Note a maximum of 50 records can be called at each request
```
