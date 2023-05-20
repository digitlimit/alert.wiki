# Message Alert

The message alert is the default alert, and very useful for displaying informational messages.

# Features
The message alert has lots of helpful methods that makes it easy to use

## Message title
If you prefer to add a title to message, call the title method

In the application
```php
   Alert::message('Your order has been placed')
   ->title('Order')
   ->flash();
```

In the blade 
```html
 <x-alert-message />
```

## Message levels

The message level is the color of the message body.

```php
Alert::message(...)->primary();
Alert::message(...)->secondary();
Alert::message(...)->success();
Alert::message(...)->info();
Alert::message(...)->error();
Alert::message(...)->warning();
Alert::message(...)->light();
Alert::message(...)->dark();
```

## Examples

> In the application
```php
   Alert::message('Your order has been processed')
   ->title('Order')
   ->success()
   ->flash();
```

> Result
<img width="1179" alt="image" src="https://github.com/digitlimit/alert/assets/2041419/8ae85e6a-8b76-4387-ba44-b6e6a8bb22c2">
