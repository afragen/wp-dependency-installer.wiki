## Frequently Asked Questions

- ### **Securing your `wp-dependencies.json`**

  Potentially anyone ( depending on your server configuration ) may have free read access to your `wp-dependencies.json` file. If you are worried that some attacker might find your personal secret `token` to download VCS repositories ( eg. from GitHub ), so take a look at this code snippet:

  ```php
  // Load wp-dependencies.json from a custom private folder.

  $wpdi   = WP_Dependency_Installer::instance( __DIR__ );

  $config = $wpdi->json_file_decode( YOUR_PRIVATE_DIR . '/wp-dependencies.json' ); 

  $wpdi->register( $config );
  $wpdi->run();

  ```

  see also: [Associative Array Config](https://github.com/afragen/wp-dependency-installer/wiki/Configuration#associative-array-config) for some other alternative solutions.


- ### **`required` vs `optional` option, what happens if i define them both?**

    Since these options have an opposite meaning, developers are free to use the one they like most from time to time. If both are defined, here it is the golden rule:
  
  - The `optional` option is always ignored when both are defined
  - The `required` option always takes precedence over the `optional` option.

  **Example:**

  ```js
  [
    {
      "name": "GitHub Updater",
      "host": "github",
      "slug": "github-updater/github-updater.php",
      "uri": "afragen/github-updater",
      "branch": "develop",
      "required": true, // <-- ie. this is a mandatory plugin dependency
      "optional": true, // <-- ie. so this is also an optional plugin? The answer is NO.
      "token": null
    },
    {
      "name": "Query Monitor",
      "host": "wordpress",
      "slug": "query-monitor/query-monitor.php",
      "uri": "https://wordpress.org/plugins/query-monitor/",
      "required": false, // <-- ie. this an optional plugin dependency
      "optional": false, // <-- ie. so this is also a mandatory plugin? The answer is NO.
      "token": null
    }
  ]
  ```

---

- ### **What happens if two plugins define or share the same plugin dependency?**

  In this case the rules to follow are the following:

  - if the plugin is not mandatory --> the first registered configuration is used
  - if the plugin is required --> the last registered configuration is used
  - in mixed cases (mandatory + optional) --> the last mandatory configuration is used

  **Plugin A**
  ```js
  [
    {
      "name": "Query Monitor",
      "host": "wordpress",
      "slug": "query-monitor/query-monitor.php",
      "uri": "https://wordpress.org/plugins/query-monitor/",
      "optional": true,
      "token": "<github token 1>" // <-- ie. this token value will never be used on all subsequent API calls
    }
  ]
  ```

  **Plugin B**
  ```js
  [
    {
      "name": "Query Monitor",
      "host": "wordpress",
      "slug": "query-monitor/query-monitor.php",
      "uri": "https://wordpress.org/plugins/query-monitor/",
      "required": true,
      "token": null  // <-- ie. instead, this token value will be used on all subsequent API calls
    }
  ]
  ```

  **Plugin C**
  ```js
  [
    {
      "name": "Query Monitor",
      "host": "wordpress",
      "slug": "query-monitor/query-monitor.php",
      "uri": "https://wordpress.org/plugins/query-monitor/",
      "optional": true,
      "token": "<github token 2>"  // <-- ie. instead, this token value will never be used on all subsequent API calls
    }
  ]
  ```

  **NB** Example needs to be fixed for non-dot-org plugin, **wp.org plugins don't not have tokens.**