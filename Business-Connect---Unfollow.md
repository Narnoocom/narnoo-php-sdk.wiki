# Unfollow a business

You can remove a business from your connect list and therefore, not engage with the business in the future.

```php
<?php
include "vendor/autoload.php";
use Narnoo\Connect\Connect;

$token 		= "xxxxxxxxxxxxxxxx";
$request 	= new Connect();
$request->setToken($token);
$param['type']	= "operator";
$param['id']	= 73;
$data 		= $request->removeBusiness( $param );


echo "<pre>";
print_r($data);
echo "</pre>";
?>

```