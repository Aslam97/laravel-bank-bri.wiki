Laravel Bank BRI requires [PHP](https://php.net) 7.2-8.0. This particular version supports Laravel 6-8.

|Version|Laravel Version|Minimum PHP Version|
|---|---|---|
|1.x.x|6.x - 8.x|7.2-8.0|

Require this package with composer.

```bash
composer require aslam/bank-bri
```

Configuration file you can publish it with the following Artisan command

```bash
php artisan vendor:publish --provider="Aslam\Bri\Providers\BriServiceProvider"
```

### Facades

### `use BriAPI` 
This package also exposes a helper function you can use if you are not a fan of Facades using 
### `briapi()`