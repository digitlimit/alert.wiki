> # Welcome to the alert wiki!
Alert is pretty easy to use and very easy to customise and extend.
There are 5 out-of-box alert types, fortunately you can easily create custom types.

## Field Alerts
```php
  Alert::field('Username looks good')
  ->name('username')
  ->tag('login')
  ->success()
  ->flash();
        
  Alert::field('Password looks bad')
  ->name('password')
  ->tag('login')
  ->error()
  ->flash();

```
<img width="1178" alt="Untitled" src="https://github.com/digitlimit/alert/assets/2041419/54345b92-3182-4b47-89bc-5e9da0fbf473">

## Modal Alerts
```php
  Alert::modal('Your message has been received, you will hear from us soon')
     ->title('Thanks!')
     ->action('Yes')
     ->cancel('Cancel')
     ->centered()
     ->large()
     ->success()
     ->flash();
```
<img width="1432" alt="image" src="https://github.com/digitlimit/alert/assets/2041419/bec8102d-86a0-4a73-859b-aa0d6ec03c32">
