# Create a reservation

To create a reservation you need to pass over the appropriate booking details.

## Reservation Array Example

```php 
<?php
array (
  'contact' => 
  array (
    'First Name' => 'James',
    'Last Name' => 'Wells',
    'Email' => 'wellzie.james@gmail.com',
    'Phone' => '0412194550',
    'Country' => 'Australia',
  ),
  'payment' => 
  array (
    'type' => 'CREDITCARD',
    'currency' => 'AUD',
  ),
  'products' => 
  array (
    0 => 
    array (
      'productId' => 578,
      'bookingCode' => 'RZ:578',
      'bookingDate' => '2018-08-10 09:00:00',
      'paymentMethod' => 'FULL_AGENT',
      'option' => 
      array (
        0 => 
        array (
          'id' => '11801',
          'label' => 'Bronze Ticket',
          'quantity' => 2,
          'price' => 20,
        ),
      ),
      'pickUp' => 
      array (
        'id' => 'To Be Advised',
      ),
      'participants' => 
      array (
        0 => 
        array (
          0 => 
          array (
            'label' => 'First Name',
            'value' => 'James',
          ),
          1 => 
          array (
            'label' => 'Last Name',
            'value' => 'Wells',
          ),
          2 => 
          array (
            'label' => 'Country',
            'value' => 'Australia',
          ),
        ),
        1 => 
        array (
          0 => 
          array (
            'label' => 'First Name',
            'value' => 'Jaclyn',
          ),
          1 => 
          array (
            'label' => 'Last Name',
            'value' => 'Wells',
          ),
          2 => 
          array (
            'label' => 'Country',
            'value' => 'Australia',
          ),
        ),
      ),
      'bookingForm' => 
      array (
        0 => 
        array (
          'label' => 'Special Requirements',
          'value' => 'None',
        ),
        1 => 
        array (
          'label' => 'Mobile',
          'value' => '0412194550',
        ),
      ),
    ),
  ),
)
?>
```

## SDK CAll

```php
<?php
include "vendor/autoload.php";
use Narnoo\Booking\Booking;

$token 		= "xxxxxxxxxxxxx";
$request 	= new Booking();
$request->setToken($token);
$bookingData	= $DATA; //JSON DATA EXAMPLE ABOVE
$data 		= $request->createReservation( $bookingData );


echo "<pre>";
print_r($data);
echo "</pre>";
?>
```

1. Token owner must have previously connected with the operator to see a result