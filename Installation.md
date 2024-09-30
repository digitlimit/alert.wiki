# Installation

> #### 1. Install Alert with composer:

```php
composer require digitlimit/alert
```

> #### 2. Publish the config file and views if necessary

```php
 php artisan vendor:publish --provider="Digitlimit\Gender\GenderServiceProvider"
```

> #### 3. Somewhere in the blade template

```html
<x-alert-message />
```

Example:

```html
@extends('layouts.default')

@section('content')
  <div class="container-xxl flex-grow-1 container-p-y">
    <div class="row">
      <div class="col-md-12">
        <x-alert-message />
      </div>
    </div>

    <div class="row">
      @include('form.profile')
    </div>        
  </div>

  @include('partials.footer')
@endsection
```

NB: Currently, the alert components are built with Twitter Bootstrap 5, and can be customized to use other CSS classes.
We need to ensure Bootstrap is included on the page.

> #### 4. Somewhere in the application

```php
<?php

namespace App\Http\Controllers;

use Alert;

class DashboardController extends Controller
{
    public function index()
    {
        Alert::message('Welcome! Please complete your profile')
            ->info()
            ->flash();

        return view('home');
    }
}
```

> #### 5. Result

<img width="1052" alt="image" src="https://github.com/digitlimit/alert/assets/2041419/5cd28524-d78c-413a-a425-a92be1796e18">
