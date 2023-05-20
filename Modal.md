# Modal Alert

The modal alert provides some fluent methods for displaying modal dialog box on the page.

# Features

## Modal title
Most times you want to give your modal an explanatory title.

In the application
```php
Alert::modal('You just completed your weekly goals')
->title('Congratulations')
->flash()
```

In the blade 
```html
 <x-alert-modal />
```

## Modal message
You can pass a message directly in the modal method
```php
Alert::modal('You just completed your weekly goals')
->flash()
```

or via the **message** method
```php
Alert::modal()
->message('You just completed your weekly goals')
->flash()
```

## Modal size
The size of the modal can be set by calling one of the available methods

```php
Alert::modal()->small()->flash();
Alert::modal()->large()->flash();
Alert::modal()->extraLarge()->flash();
Alert::modal()->fullscreen()->flash();
```

## Modal Position
The position of the modal on the screen can be controlled by calling one of the available methods

```php
Alert::modal()->centered()->flash();
```

## Modal Scrollability
To make the modal scrollable, you call the scrollable method

```php
Alert::modal()->scrollable()->flash();
```

## Modal Buttons
Sometimes we want to have some actions buttons on the modal.
You can achieve this by calling the action and cancel methods

```php
Alert::modal('Sure you want to approve request?')
->action('Yes', route('visa.approve', $request->id))
->cancel('Cancel')
->flash();
```

## Modal View
The modal view allows you to pass a view to the modal

**Example**
> 1. Create a view - resources/views/form/signup.blade.php

```html
<div class="container">
    <div class="row">
        <div class="col-lg-12">
            <form class="mt-3">
                <div class="mb-3">
                  <label for="email" class="form-label">Email address</label>
                  <input type="email" class="form-control" id="email" aria-describedby="emailHelp">
                  <div id="emailHelp" class="form-text">We'll never share your email with anyone else.</div>
                </div>
                <div class="mb-3">
                  <label for="password" class="form-label">Password</label>
                  <input type="password" class="form-control" id="password">
                </div>
                <button type="submit" class="btn btn-primary">Submit</button>
            </form>            
        </div>
    </div>
</div>
```

> 2. In the application
```php
      Alert::modal()
      ->view(view('form.signup', ['name' => 'Emeka']))
      ->centered()
      ->flash();
```

> 3. Result
<img width="1436" alt="image" src="https://github.com/digitlimit/alert/assets/2041419/94d4b1f5-4019-41bf-a104-0c16cd8fcba9">




**Example**

In the application

```php
Alert::field('Username looks bad')
->name('username')
->tag('login')
->error()
->flash();
```

In the blade

```html
<x-alert-field name="username" tag="login" />
```

**Field level**

The field level is the color of the field message. The available levels are:

```php
Alert::field(...)->name(...)->primary();
Alert::field(...)->name(...)->secondary();
Alert::field(...)->name(...)->success();
Alert::field(...)->name(...)->info();
Alert::field(...)->name(...)->error();
Alert::field(...)->name(...)->warning();
Alert::field(...)->name(...)->light();
Alert::field(...)->name(...)->dark();
```

**More Examples**

**Example 1**

In the application

```php
Alert::field('Username looks good')
->name('username')
->tag('login')
->success()
->flash();

Alert::field('Password looks bad')
->name('passsword')
->tag('login')
->error()
->flash();
```

In the blade

```html
<div class="col-lg-12 mb4">
  <div class="card mb-4">
    <div class="card-body">

      <form class="row g-3 needs-validation" novalidate>
        <div class="col-md-6 position-relative">
          <label for="username" class="form-label">Username</label>
          <input type="text" class="form-control" id="username" value="" required>
          <x-alert-field name="username" tag="login" />
        </div>
        <div class="col-md-6 position-relative">
          <label for="password" class="form-label">Password</label>
          <input type="password" class="form-control" id="password" value="" required>
          <x-alert-field name="password" tag="login" />
        </div>
        <div class="col-12">
          <button class="btn btn-primary" type="submit">Update</button>
        </div>
      </form>
      
    </div>
  </div>
</div>
```

Result

<img width="1178" alt="Untitled" src="https://github.com/digitlimit/alert/assets/2041419/f28ffc3d-43ba-4132-92ac-d9e1c29631d4">
