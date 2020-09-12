* Use following command to install:

```bash
composer require srmklive/paypal:~2.0|~3.0
```

If you wish to use PayPal Express Checkout API, please use the following command:

```bash
composer require srmklive/paypal:~1.0
```

Perform the following steps if you are using Laravel 5.4 or less.

* Add the service provider to your `providers[]` array in `config/app.php` file like: 

```php
Srmklive\PayPal\Providers\PayPalServiceProvider::class
```

* Add the alias to your `aliases[]` array in `config/app.php` file like: 

```php
'PayPal' => Srmklive\PayPal\Facades\PayPal::class
```

* Run the following command to publish configuration:

```bash
php artisan vendor:publish --provider "Srmklive\PayPal\Providers\PayPalServiceProvider"
```

After the above process is completed, you need to setup the configuration.