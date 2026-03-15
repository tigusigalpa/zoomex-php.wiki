This guide will walk you through installing the Zoomex PHP Client library.

## Requirements

Before installing, ensure your system meets these requirements:

- **PHP**: 8.1, 8.2, or 8.3
- **Composer**: Latest version recommended
- **Laravel**: 9.x, 10.x, 11.x, or 12.x (optional, for Laravel integration)
- **Extensions**: `curl`, `json`, `mbstring`

## Installation via Composer

### Standard Installation

Install the package using Composer:

```bash
composer require tigusigalpa/zoomex-php
```

### Development Installation

If you want to contribute or run tests:

```bash
composer require tigusigalpa/zoomex-php --dev
```

## Verify Installation

After installation, verify the package is installed correctly:

```bash
composer show tigusigalpa/zoomex-php
```

You should see output similar to:

```
name     : tigusigalpa/zoomex-php
descrip. : PHP client for Zoomex cryptocurrency exchange API v3
versions : * 1.0.0
```

## Laravel Installation

If you're using Laravel, the package will auto-register via package discovery. No additional steps needed!

### Publish Configuration (Optional)

To customize the configuration, publish the config file:

```bash
php artisan vendor:publish --tag=zoomex-config
```

This creates `config/zoomex.php` in your Laravel application.

## Standalone PHP Installation

For non-Laravel projects, simply require the Composer autoloader:

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use Tigusigalpa\Zoomex\Client;

$client = new Client([
    'api_key' => 'your_api_key',
    'secret_key' => 'your_secret_key',
]);
```

## Updating the Package

To update to the latest version:

```bash
composer update tigusigalpa/zoomex-php
```

To update to a specific version:

```bash
composer require tigusigalpa/zoomex-php:^1.0
```

## Troubleshooting Installation

### Composer Memory Issues

If you encounter memory limit errors:

```bash
php -d memory_limit=-1 /path/to/composer.phar require tigusigalpa/zoomex-php
```

### Missing Extensions

If you get errors about missing PHP extensions:

**Ubuntu/Debian:**
```bash
sudo apt-get install php8.1-curl php8.1-json php8.1-mbstring
```

**macOS (Homebrew):**
```bash
brew install php@8.1
```

**Windows:**
Enable extensions in `php.ini`:
```ini
extension=curl
extension=json
extension=mbstring
```

### Version Conflicts

If you have dependency conflicts, try:

```bash
composer require tigusigalpa/zoomex-php --ignore-platform-reqs
```

Or update your `composer.json` to allow compatible versions:

```json
{
    "require": {
        "tigusigalpa/zoomex-php": "^1.0",
        "php": "^8.1"
    }
}
```

## Next Steps

Now that you've installed the package, proceed to:

- **[Configuration](Configuration)** - Set up your API credentials
- **[Quick Start Guide](Quick-Start-Guide)** - Make your first API call
- **[REST API Usage](REST-API-Usage)** - Learn the basics

## Need Help?

- Check the [FAQ](FAQ) for common installation issues
- Visit [Troubleshooting](Troubleshooting) for detailed solutions
- Open an [issue](https://github.com/tigusigalpa/zoomex-php/issues) if you're stuck
