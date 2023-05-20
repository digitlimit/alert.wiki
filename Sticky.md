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
   ->action('Pay', route('subscriptions.payment'))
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

# Sticky Forget
Since Stickies are very persistent, you can use the forget method to remove when necessary.

This will remove an untagged sticky
```php
   Alert::stickForget();
```

This will remove a sticky tagged **billing**
```php
   Alert::stickForget('billing');
```