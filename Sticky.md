# Sticky Alert

The type of alert sticks to the page throughout page refreshes or on different pages until its forget method is called.

# Features

## Sticky title
If you prefer to add a title to Sticky, call the title method

In the application
```php
   Alert::sticky('Your subscription has expired and we are unable to charge your credit card')
   ->title('Billing')
   ->flash();
```

In the blade 
```html
 <x-alert-sticky />
```

## Sticky message
You can pass a message directly in the sticky method
```php
   Alert::sticky('Your subscription has expired and we are unable to charge your credit card')
   ->flash()
```

or via the **message** method
```php
   Alert::sticky()
   ->message('Your subscription has expired and we are unable to charge your credit card')
   ->flash()
```


## Sticky Action Button
Sometimes we want to have an action button on the sticky.

```php
   Alert::modal('Your subscription has expired and we are unable to charge your credit card')
   ->title('Billing')
   ->action('Pay', route('billing.subscriptions.payment'))
   ->flash();
```
<img width="1180" alt="image" src="https://github.com/digitlimit/alert/assets/2041419/ca1923ad-bca4-4e49-9bfa-3e424109950b">


## Sticky levels

The sticky level is the color of the sticky title. Choose from any of the following.

```php
Alert::sticky(...)->primary();
Alert::sticky(...)->secondary();
Alert::sticky(...)->success();
Alert::sticky(...)->info();
Alert::sticky(...)->error();
Alert::sticky(...)->warning();
Alert::sticky(...)->light();
Alert::sticky(...)->dark();
```

## Sticky Forget
Since Stickies are very persistent, you can use the forget method to remove when necessary.

This will remove an untagged sticky
```php
   Alert::stickForget();
```

This will remove a sticky tagged **billing**
```php
   Alert::stickForget('billing');
```

## Examples

> In the application
```php
   Alert::sticky('Your subscription has expired and we are unable to charge your credit card')
   ->title('Billing')
   ->action('Pay', '/billing/subscription/payment')
   ->tag('billing')
   ->warning()
   ->flash();

   Alert::sticky('Your trial period will expire in 4 days')
   ->title('Membership')
   ->action('Upgrade', '/memberships/upgrade')
   ->tag('membership')
   ->info()
   ->flash();
```

> In the blade 
```html
   <x-alert-sticky tag="billing" />
   <x-alert-sticky tag="membership" />
```

> Result
<img width="1176" alt="image" src="https://github.com/digitlimit/alert/assets/2041419/83e82ddd-f914-4b34-b37b-dff306f93464">

> Somewhere later, ideally, after a successful action
```php
<?php

namespace App\Http\Controllers;

use Digitlimit\Alert\Facades\Alert;

class BillingController extends Controller
{
    public function payment()
    {
       // payment completed 
       // etc
  
       Alert::stickyForget('billing');
    }
}
```
