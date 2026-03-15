Learn how to configure the Zoomex PHP Client for your application.

## Table of Contents

- [Laravel Configuration](#laravel-configuration)
- [Standalone Configuration](#standalone-configuration)
- [Configuration Options](#configuration-options)
- [Environment Variables](#environment-variables)
- [Multiple Configurations](#multiple-configurations)

## Laravel Configuration

### Publishing Config File

First, publish the configuration file:

```bash
php artisan vendor:publish --tag=zoomex-config
```

This creates `config/zoomex.php` with the following default structure:

```php
<?php

return [
    'api_key' => env('ZOOMEX_API_KEY', ''),
    'secret_key' => env('ZOOMEX_SECRET_KEY', ''),
    'testnet' => env('ZOOMEX_TESTNET', false),
    'recv_window' => env('ZOOMEX_RECV_WINDOW', 5000),
    'timeout' => env('ZOOMEX_TIMEOUT', 30),
    'connect_timeout' => env('ZOOMEX_CONNECT_TIMEOUT', 10),
];
```

### Environment Variables

Add your credentials to `.env`:

```env
ZOOMEX_API_KEY=your_api_key_here
ZOOMEX_SECRET_KEY=your_secret_key_here
ZOOMEX_TESTNET=false
ZOOMEX_RECV_WINDOW=5000
ZOOMEX_TIMEOUT=30
ZOOMEX_CONNECT_TIMEOUT=10
```

### Using the Facade

Once configured, use the Facade anywhere in your Laravel app:

```php
use Tigusigalpa\Zoomex\Facades\Zoomex;

$serverTime = Zoomex::market()->getServerTime();
```

### Dependency Injection

Or inject the client via the container:

```php
use Tigusigalpa\Zoomex\Contracts\ClientInterface;

class TradingController extends Controller
{
    public function __construct(
        private ClientInterface $zoomex
    ) {}

    public function index()
    {
        $balance = $this->zoomex->account()->getWalletBalance($request);
        return view('trading.index', compact('balance'));
    }
}
```

## Standalone Configuration

### Array Configuration

Create a client with an array of options:

```php
use Tigusigalpa\Zoomex\Client;

$client = new Client([
    'api_key' => 'your_api_key',
    'secret_key' => 'your_secret_key',
    'testnet' => false,
    'recv_window' => 5000,
    'timeout' => 30,
    'connect_timeout' => 10,
]);
```

### Fluent Builder Pattern

Use the fluent builder for a more readable configuration:

```php
use Tigusigalpa\Zoomex\Client;

$client = Client::make()
    ->withApiKey('your_api_key')
    ->withSecretKey('your_secret_key')
    ->withTestnet(false)
    ->withRecvWindow(5000);
```

### Loading from Environment

Load configuration from environment variables:

```php
use Tigusigalpa\Zoomex\Client;

$client = new Client([
    'api_key' => getenv('ZOOMEX_API_KEY'),
    'secret_key' => getenv('ZOOMEX_SECRET_KEY'),
    'testnet' => getenv('ZOOMEX_TESTNET') === 'true',
]);
```

## Configuration Options

### Required Options

| Option | Type | Description |
|--------|------|-------------|
| `api_key` | string | Your Zoomex API key (required for private endpoints) |
| `secret_key` | string | Your Zoomex secret key (required for private endpoints) |

### Optional Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `testnet` | bool | `false` | Use testnet instead of mainnet |
| `recv_window` | int | `5000` | Receive window in milliseconds (max 60000) |
| `timeout` | int | `30` | HTTP request timeout in seconds |
| `connect_timeout` | int | `10` | HTTP connection timeout in seconds |

### API Keys

To obtain API keys:

1. Log in to your [Zoomex account](https://www.zoomex.com/)
2. Navigate to **API Management**
3. Click **Create New Key**
4. Set permissions (read, trade, withdraw as needed)
5. Save your API key and secret securely

⚠️ **Security Warning**: Never commit API keys to version control!

### Receive Window

The receive window determines how long a request is valid:

```php
// Default: 5000ms (5 seconds)
$client = Client::make()
    ->withRecvWindow(5000);

// Increase for slower connections
$client = Client::make()
    ->withRecvWindow(10000); // 10 seconds
```

**Note**: Maximum receive window is 60000ms (60 seconds).

### Timeouts

Configure HTTP timeouts based on your needs:

```php
$client = new Client([
    'api_key' => 'your_key',
    'secret_key' => 'your_secret',
    'timeout' => 60,          // Total request timeout
    'connect_timeout' => 15,  // Connection establishment timeout
]);
```

## Environment Variables

### Recommended .env Setup

```env
# API Credentials
ZOOMEX_API_KEY=your_api_key_here
ZOOMEX_SECRET_KEY=your_secret_key_here

# Environment
ZOOMEX_TESTNET=false

# Performance Tuning
ZOOMEX_RECV_WINDOW=5000
ZOOMEX_TIMEOUT=30
ZOOMEX_CONNECT_TIMEOUT=10
```

### Loading .env in Standalone PHP

Use `vlucas/phpdotenv` for standalone projects:

```bash
composer require vlucas/phpdotenv
```

```php
use Dotenv\Dotenv;
use Tigusigalpa\Zoomex\Client;

$dotenv = Dotenv::createImmutable(__DIR__);
$dotenv->load();

$client = new Client([
    'api_key' => $_ENV['ZOOMEX_API_KEY'],
    'secret_key' => $_ENV['ZOOMEX_SECRET_KEY'],
    'testnet' => $_ENV['ZOOMEX_TESTNET'] === 'true',
]);
```

## Multiple Configurations

### Different Environments

Create separate clients for different purposes:

```php
// Production client
$prodClient = Client::make()
    ->withApiKey($prodApiKey)
    ->withSecretKey($prodSecret)
    ->withTestnet(false);

// Testnet client
$testClient = Client::make()
    ->withApiKey($testApiKey)
    ->withSecretKey($testSecret)
    ->withTestnet(true);

// Read-only client (no credentials needed for public endpoints)
$publicClient = new Client();
$serverTime = $publicClient->market()->getServerTime();
```

### Multiple Accounts

Manage multiple trading accounts:

```php
$accounts = [
    'main' => new Client([
        'api_key' => $mainApiKey,
        'secret_key' => $mainSecret,
    ]),
    'backup' => new Client([
        'api_key' => $backupApiKey,
        'secret_key' => $backupSecret,
    ]),
];

// Use specific account
$balance = $accounts['main']->account()->getWalletBalance($request);
```

## WebSocket Configuration

WebSocket client uses the same configuration:

```php
use Tigusigalpa\Zoomex\WebSocket;

$ws = new WebSocket([
    'api_key' => 'your_api_key',
    'secret_key' => 'your_secret_key',
    'testnet' => false,
]);

$ws->subscribePrivateOrders(function ($data) {
    // Handle order updates
});

$ws->run();
```

## Best Practices

### 1. Use Environment Variables

Never hardcode credentials:

```php
// ❌ Bad
$client = new Client([
    'api_key' => 'abc123',
    'secret_key' => 'secret456',
]);

// ✅ Good
$client = new Client([
    'api_key' => env('ZOOMEX_API_KEY'),
    'secret_key' => env('ZOOMEX_SECRET_KEY'),
]);
```

### 2. Separate Testnet and Production

Use different API keys for testnet and production:

```php
$client = new Client([
    'api_key' => env('ZOOMEX_TESTNET') 
        ? env('ZOOMEX_TESTNET_API_KEY')
        : env('ZOOMEX_API_KEY'),
    'secret_key' => env('ZOOMEX_TESTNET')
        ? env('ZOOMEX_TESTNET_SECRET_KEY')
        : env('ZOOMEX_SECRET_KEY'),
    'testnet' => env('ZOOMEX_TESTNET', false),
]);
```

### 3. Validate Configuration

Check configuration before making requests:

```php
if (empty(env('ZOOMEX_API_KEY'))) {
    throw new \RuntimeException('ZOOMEX_API_KEY not configured');
}

$client = new Client([
    'api_key' => env('ZOOMEX_API_KEY'),
    'secret_key' => env('ZOOMEX_SECRET_KEY'),
]);
```

### 4. Use Singleton in Laravel

Let Laravel manage the client lifecycle:

```php
// The service provider already registers as singleton
// Just inject where needed
public function __construct(ClientInterface $zoomex)
{
    $this->zoomex = $zoomex;
}
```

## Next Steps

- **[Quick Start Guide](Quick-Start-Guide)** - Make your first API call
- **[Authentication](Authentication)** - Understand request signing
- **[REST API Usage](REST-API-Usage)** - Learn the API basics
- **[Testnet Usage](Testnet-Usage)** - Test safely with testnet

## Troubleshooting

### "Invalid API key" Error

- Verify your API key is correct
- Check if the key has the required permissions
- Ensure you're using the correct environment (testnet vs mainnet)

### "Timestamp expired" Error

- Check your system clock is synchronized
- Increase the `recv_window` value
- Verify your server's timezone is correct

### Connection Timeouts

- Increase `timeout` and `connect_timeout` values
- Check your network connection
- Verify firewall settings allow HTTPS connections

For more help, see [Troubleshooting](Troubleshooting).
