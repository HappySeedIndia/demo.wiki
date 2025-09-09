Welcome to the composer demo wiki!

## Running Composer scripts

```
"scripts": {
    "post-install-cmd": [
      "@drupal-setup"
    ],
    "post-update-cmd": [
      "@drupal-setup"
    ],
    "drupal-setup": [
      "echo '🚀 Running Drupal setup tasks...'",
      "./vendor/bin/drush cr",
      "./vendor/bin/drush updb -y"
    ],
    "refresh-site": [
      "echo '🔄 Rebuilding site cache and configs...'",
      "./vendor/bin/drush cim -y",
      "./vendor/bin/drush cr"
    ]
  }
```

## Applying patches