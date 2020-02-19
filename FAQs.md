## Frequently Asked Questions

- **Q1: `required` vs `optional` option, what happens if i define them both?**

  The `required` option always takes precedence over the `optional` option.

  The `optional` option is always ignored when both are defined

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