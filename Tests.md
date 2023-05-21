# Testing

## The package uses the following for testing
- https://github.com/orchestral/testbench
- https://github.com/pestphp/pest

## To run the tests
```php
php vendor/bin/testbench package:test
```

## Test coverage

```php
XDEBUG_MODE=coverage php vendor/bin/testbench package:test --coverage
```
The test covers about 81.2% of the source code.
More tests will be added to target 100% coverage in beta version.

To run coverage, xdebug needs to installed 
```php
pecl install xdebug
```