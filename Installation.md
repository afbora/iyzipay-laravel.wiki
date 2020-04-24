Simply install the package through Composer. From here the package will automatically register its service provider and facade.

```
composer require afbora/iyzipay-laravel
```

Or add package to your composer.json file , and run `composer install`.

```
"afbora/iyzipay-laravel": "^1.0"
```

Add service provider to your `providers` array in `config/app.php` file.

```php
Afbora\IyzipayLaravel\IyzipayLaravelServiceProvider::class
```

## Config
To publish the config file, run the following:

```bash
$ php artisan vendor:publish --provider="Afbora\IyzipayLaravel\IyzipayLaravelServiceProvider"
```

You should modify `config/iyzipay.php` file and map your billable model. Think billable model as your customers. This is initially mapped to your `App/User` model, but you may change this to `App/Organization` model.

```php
'billableModel' => 'App\User'
```

You must be sure that you have environment variables below, and be sure about they are correct credentials:

**.env**

```
IYZIPAY_BASE_URL=BASE_URL_HERE
IYZIPAY_API_KEY=YOUR_KEY_HERE
IYZIPAY_SECRET_KEY=YOUR_SECRET_KEY_HERE
```

At last, you must migrate package tables to your project.

```bash
$ php artisan migrate
```