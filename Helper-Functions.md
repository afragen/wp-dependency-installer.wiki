The following is a small list of useful functions that other third-party developers can use to follow their best installation strategy:

```php
// Get Plugin Dependencies status.

WP_Dependency_Installer::instance()->is_installed( "github-updater/github-updater.php" );
WP_Dependency_Installer::instance()->is_active( "github-updater/github-updater.php" );
WP_Dependency_Installer::instance()->is_required( "github-updater/github-updater.php" );
WP_Dependency_Installer::instance()->is_required( [
  "name"     => "GitHub Updater",
  "host"     => "github",
  "slug"     => "github-updater/github-updater.php",
  "uri"      => "afragen/github-updater",
  "branch"   => "develop",
  "required" => true, // To be required,
  "optional" => true, // or not to be required, what is the answer? 😨 
  "token"    => null
] );

// Get Plugin Dependencies config.

WP_Dependency_Installer::instance()->get_config( "github-updater/github-updater.php" );
WP_Dependency_Installer::instance()->get_config( ); // retrieve all registered / running configs.

// Custom Plugin Dependencies.

WP_Dependency_Installer::instance()->install( "github-updater/github-updater.php" );
WP_Dependency_Installer::instance()->active( "github-updater/github-updater.php" );
```

For more information refer to the source code