## Installation

WP Dependency Installer v2.0.0 or greater now requires PHP 5.6 or greater and WordPress 5.1 or greater.

Install the package via composer.

Run the composer command: ```composer require afragen/wp-dependency-installer```

Then create a new `wp-dependencies.json` file.

```cp ./vendor/afragen/wp-dependency-installer/wp-dependencies-example.json wp-dependencies.json```

You will then need to update `wp-dependencies.json` to suit your requirements.

Add the following lines to your plugin or to your theme's `functions.php` file.

```php
include_once( __DIR__ . '/vendor/autoload.php' );
WP_Dependency_Installer::instance()->run( __DIR__ );
```
