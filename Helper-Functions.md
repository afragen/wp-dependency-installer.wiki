The following is a small list of useful functions that other third-party developers can use to follow their best installation strategy:

#### Dependency Installer.

```php
$wpdi = WP_Dependency_Installer::instance( __DIR__ );
```

#### Dependencies status.

```php
$wpdi->is_installed( "github-updater/github-updater.php" );
$wpdi->is_active( "github-updater/github-updater.php" );
$wpdi->is_required( "github-updater/github-updater.php" );
$wpdi->is_required( [
  "name"     => "GitHub Updater",
  "host"     => "github",
  "slug"     => "github-updater/github-updater.php",
  "uri"      => "afragen/github-updater",
  "branch"   => "develop",
  "required" => true, // To be required,
  "optional" => true, // or not to be required, what is the answer? 😨 
  "token"    => null
] );
```

#### Dependencies config.

```php
$wpdi->get_config( );                                             // retrieve all registered / running configs.
$wpdi->get_config( "github-updater/github-updater.php" );         // retrieve registered plugin configuration array.
$wpdi->get_config( "github-updater/github-updater.php", 'name' ); // retrieve specific plugin configs.
$wpdi->get_config( "github-updater/github-updater.php", 'host' );
$wpdi->get_config( "github-updater/github-updater.php", 'token' );
```

#### Custom dependencies.

```php
$wpdi->install( "github-updater/github-updater.php" );
$wpdi->active( "github-updater/github-updater.php" );
```

For more information refer to the source code