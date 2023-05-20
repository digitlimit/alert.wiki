# Notify Alert

The notify alert provides some fluent methods for displaying notification messages.

# Features

## Notify title
You can add a title to notify via the title method.

> In the application
```php
Alert::notify('Backup completed successfully')
->title('Backup Progress')
->flash()
```

> In the blade 
```html
 <x-alert-notify />
```

## Sticky message
> You can pass a message directly in the sticky method

```php
Alert::sticky('Backup completed successfully')
->flash()
```

> or via the **message** method

```php
Alert::notify()
->message('You just completed your weekly goals')
->flash()
```

## Notify Position
The position of the notify on the screen can be controlled by calling one of the available methods

```php
Alert::notify()->centered()->flash();
Alert::notify()->centered()->flash();
Alert::notify()->topLeft()->flash();
Alert::notify()->topRight()->flash();
Alert::notify()->topCenter()->flash();
Alert::notify()->bottomLeft()->flash();
Alert::notify()->bottomRight()->flash();
Alert::notify()->bottomCenter()->flash();
```

## Notify levels

The notify level is the color of the modal title. Choose from any of the following.

```php
Alert::notify(...)->primary();
Alert::notify(...)->secondary();
Alert::notify(...)->success();
Alert::notify(...)->info();
Alert::notify(...)->error();
Alert::notify(...)->warning();
Alert::notify(...)->light();
Alert::notify(...)->dark();
```
