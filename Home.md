> # Welcome to the alert wiki!
Alert is a Laravel package for displaying different types of messages in Laravel application views. It's designed to make flashing messages in Laravel Applications a breeze, with a lot of easy-to-use and fluent methods.

The alert is pretty easy to use, customize and extend. There are 6 out-of-box alert types, fortunately, you can easily create custom types.

## Message Alert
```php
   Alert::message('Welcome! Please complete your profile')
   ->info()
   ->flash();
```
<img width="1171" alt="image" src="https://github.com/digitlimit/alert/assets/2041419/399989c6-d58f-462f-aef5-04c4b4f1e0b3">

## Sticky Alert
```php
   Alert::sticky('Your subscription has expired and we are unable to charge your credit card')
   ->title('Billing')
   ->action('Yes', '/')
   ->tag('contact')
   ->warning()
   ->flash();
```

Then much later from anywhere
```php
Alert::stickForget('contact')
```
<img width="1180" alt="image" src="https://github.com/digitlimit/alert/assets/2041419/d7e20f6c-7cb7-499f-9324-d6210438e1d4">


## Field Alert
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

## FieldBag Alert
```php
   $validator = validator(
       [
          'username' => '', 
          'password' => 'pass'
       ], 
       [
          'username' => 'required', 
          'password' => 'required|min:6'
       ]
   );

   Alert::fieldBag($validator)
   ->error()
   ->flash();
```

<img width="1177" alt="image" src="https://github.com/digitlimit/alert/assets/2041419/df8cb20a-95e0-49cf-ace0-4d572b4d0083">


## Modal Alert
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

## Notify Alert
```php
  Alert::notify('Some errors occurred!')
  ->title('Opps!')
  ->bottomRight()
  ->tag('contact')
  ->error()
  ->flash();
```

<img width="1166" alt="image" src="https://github.com/digitlimit/alert/assets/2041419/c0b0e8bb-d91f-4176-adba-9556223dcd26">

