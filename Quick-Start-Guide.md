Get up and running with the Zoomex PHP Client in just a few minutes!

## Prerequisites

Before you begin, make sure you have:

- ✅ PHP 8.1 or higher installed
- ✅ Composer installed
- ✅ Zoomex API credentials (for private endpoints)

## Step 1: Install the Package

```bash
composer require tigusigalpa/zoomex-php
```

## Step 2: Create Your First Client

### For Laravel

Add credentials to `.env`:

```env
ZOOMEX_API_KEY=your_api_key
ZOOMEX_SECRET_KEY=your_secret_key
ZOOMEX_TESTNET=true
```

Use the Facade:

```php
use Tigusigalpa\Zoomex\Facades\Zoomex;

$serverTime = Zoomex::market()->getServerTime();
print_r($serverTime);
```

### For Standalone PHP

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use Tigusigalpa\Zoomex\Client;

$client = Client::make()
    ->withApiKey('your_api_key')
    ->withSecretKey('your_secret_key')
    ->withTestnet(true);

$serverTime = $client->market()->getServerTime();
print_r($serverTime);
```

## Step 3: Make Your First API Call

### Get Server Time (Public Endpoint)

No authentication required:

```php
use Tigusigalpa\Zoomex\Client;

$client = new Client();
$serverTime = $client->market()->getServerTime();

echo "Server time: " . $serverTime['timeSecond'] . "\n";
```

### Get Market Tickers

```php
use Tigusigalpa\Zoomex\Client;
use Tigusigalpa\Zoomex\DTO\Market\GetTickersRequest;
use Tigusigalpa\Zoomex\Enums\Category;

$client = new Client();

$request = new GetTickersRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT'
);

$tickers = $client->market()->getTickers($request);

foreach ($tickers['list'] as $ticker) {
    echo "Symbol: {$ticker['symbol']}\n";
    echo "Last Price: {$ticker['lastPrice']}\n";
    echo "24h Change: {$ticker['price24hPcnt']}%\n";
}
```

### Get Wallet Balance (Private Endpoint)

Requires authentication:

```php
use Tigusigalpa\Zoomex\Client;
use Tigusigalpa\Zoomex\DTO\Account\GetWalletBalanceRequest;
use Tigusigalpa\Zoomex\Enums\AccountType;

$client = Client::make()
    ->withApiKey('your_api_key')
    ->withSecretKey('your_secret_key')
    ->withTestnet(true);

$request = new GetWalletBalanceRequest(
    accountType: AccountType::CONTRACT
);

$balance = $client->account()->getWalletBalance($request);

foreach ($balance['list'] as $account) {
    echo "Total Equity: {$account['totalEquity']}\n";
    echo "Available Balance: {$account['totalAvailableBalance']}\n";
}
```

## Step 4: Place Your First Order

⚠️ **Warning**: This will place a real order on testnet!

```php
use Tigusigalpa\Zoomex\Client;
use Tigusigalpa\Zoomex\DTO\Trade\PlaceOrderRequest;
use Tigusigalpa\Zoomex\Enums\Category;
use Tigusigalpa\Zoomex\Enums\OrderSide;
use Tigusigalpa\Zoomex\Enums\OrderType;
use Tigusigalpa\Zoomex\Enums\TimeInForce;

$client = Client::make()
    ->withApiKey('your_api_key')
    ->withSecretKey('your_secret_key')
    ->withTestnet(true); // Always use testnet first!

$request = new PlaceOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    side: OrderSide::BUY,
    orderType: OrderType::LIMIT,
    qty: '0.001',
    price: '30000',
    timeInForce: TimeInForce::GTC
);

try {
    $order = $client->trade()->placeOrder($request);
    echo "Order placed successfully!\n";
    echo "Order ID: {$order['orderId']}\n";
} catch (\Tigusigalpa\Zoomex\Exceptions\ZoomexApiException $e) {
    echo "API Error: {$e->getMessage()}\n";
    echo "Error Code: {$e->retCode}\n";
}
```

## Step 5: Subscribe to WebSocket

Real-time market data:

```php
use Tigusigalpa\Zoomex\WebSocket;

$ws = new WebSocket([
    'testnet' => true,
]);

// Subscribe to orderbook
$ws->subscribeOrderbook('BTCUSDT', 50, function ($data) {
    echo "Orderbook update received\n";
    echo "Best bid: {$data['b'][0][0]} @ {$data['b'][0][1]}\n";
    echo "Best ask: {$data['a'][0][0]} @ {$data['a'][0][1]}\n";
});

echo "WebSocket running... Press Ctrl+C to stop\n";
$ws->run();
```

## Complete Example

Here's a complete working example:

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use Tigusigalpa\Zoomex\Client;
use Tigusigalpa\Zoomex\DTO\Market\GetTickersRequest;
use Tigusigalpa\Zoomex\DTO\Account\GetWalletBalanceRequest;
use Tigusigalpa\Zoomex\Enums\Category;
use Tigusigalpa\Zoomex\Enums\AccountType;
use Tigusigalpa\Zoomex\Exceptions\ZoomexApiException;

// Create client
$client = Client::make()
    ->withApiKey(getenv('ZOOMEX_API_KEY'))
    ->withSecretKey(getenv('ZOOMEX_SECRET_KEY'))
    ->withTestnet(true);

try {
    // 1. Get server time
    echo "=== Server Time ===\n";
    $time = $client->market()->getServerTime();
    echo "Time: {$time['timeSecond']}\n\n";

    // 2. Get market tickers
    echo "=== Market Tickers ===\n";
    $tickersRequest = new GetTickersRequest(
        category: Category::LINEAR,
        symbol: 'BTCUSDT'
    );
    $tickers = $client->market()->getTickers($tickersRequest);
    
    if (!empty($tickers['list'])) {
        $ticker = $tickers['list'][0];
        echo "Symbol: {$ticker['symbol']}\n";
        echo "Last Price: {$ticker['lastPrice']}\n";
        echo "24h Volume: {$ticker['volume24h']}\n\n";
    }

    // 3. Get wallet balance
    echo "=== Wallet Balance ===\n";
    $balanceRequest = new GetWalletBalanceRequest(
        accountType: AccountType::CONTRACT
    );
    $balance = $client->account()->getWalletBalance($balanceRequest);
    
    if (!empty($balance['list'])) {
        $account = $balance['list'][0];
        echo "Total Equity: {$account['totalEquity']}\n";
        echo "Available: {$account['totalAvailableBalance']}\n";
    }

} catch (ZoomexApiException $e) {
    echo "API Error: {$e->getMessage()}\n";
    echo "Code: {$e->retCode}\n";
    echo "Message: {$e->retMsg}\n";
} catch (\Exception $e) {
    echo "Error: {$e->getMessage()}\n";
}
```

## Common Patterns

### Error Handling

Always wrap API calls in try-catch:

```php
use Tigusigalpa\Zoomex\Exceptions\ZoomexApiException;
use Tigusigalpa\Zoomex\Exceptions\ZoomexRequestException;

try {
    $result = $client->market()->getTickers($request);
} catch (ZoomexApiException $e) {
    // API returned an error
    echo "API Error: {$e->retCode} - {$e->retMsg}\n";
} catch (ZoomexRequestException $e) {
    // HTTP request failed
    echo "Request Error: {$e->getMessage()}\n";
}
```

### Using Enums

The library provides type-safe enums:

```php
use Tigusigalpa\Zoomex\Enums\Category;
use Tigusigalpa\Zoomex\Enums\OrderSide;
use Tigusigalpa\Zoomex\Enums\OrderType;
use Tigusigalpa\Zoomex\Enums\TimeInForce;

// Use enums instead of strings
$request = new PlaceOrderRequest(
    category: Category::LINEAR,      // Not 'linear'
    symbol: 'BTCUSDT',
    side: OrderSide::BUY,            // Not 'Buy'
    orderType: OrderType::LIMIT,     // Not 'Limit'
    qty: '0.001',
    price: '50000',
    timeInForce: TimeInForce::GTC    // Not 'GTC'
);
```

### Pagination

Handle paginated responses:

```php
$cursor = null;
$allOrders = [];

do {
    $request = new GetOrderHistoryRequest(
        category: Category::LINEAR,
        cursor: $cursor,
        limit: 50
    );
    
    $response = $client->trade()->getOrderHistory($request);
    $allOrders = array_merge($allOrders, $response['list']);
    
    $cursor = $response['nextPageCursor'] ?? null;
} while ($cursor !== null);

echo "Total orders: " . count($allOrders) . "\n";
```

## Next Steps

Now that you've made your first API calls, explore:

- **[REST API Usage](REST-API-Usage)** - Detailed REST API guide
- **[Market Data API](Market-Data-API)** - All market data endpoints
- **[Trading API](Trading-API)** - Order management
- **[WebSocket Usage](WebSocket-Usage)** - Real-time data streaming
- **[Error Handling](Error-Handling)** - Proper error handling
- **[Code Examples](Code-Examples)** - More practical examples

## Tips for Beginners

### 1. Start with Testnet

Always test with testnet first:

```php
$client = Client::make()
    ->withTestnet(true); // Use testnet
```

### 2. Use Public Endpoints First

Practice with public endpoints (no auth required):

- `getServerTime()`
- `getTickers()`
- `getOrderbook()`
- `getKline()`

### 3. Check Response Structure

Print responses to understand the data:

```php
$tickers = $client->market()->getTickers($request);
print_r($tickers);
```

### 4. Read Error Messages

Error messages are helpful:

```php
catch (ZoomexApiException $e) {
    echo "Error: {$e->retMsg}\n"; // Read this!
}
```

### 5. Consult Official Docs

Cross-reference with [Zoomex API docs](https://zoomexglobal.github.io/docs/v3/intro) for parameter details.

## Need Help?

- Check the [FAQ](FAQ) for common questions
- Review [Code Examples](Code-Examples) for more patterns
- Visit [Troubleshooting](Troubleshooting) for issues
- Open an [issue](https://github.com/tigusigalpa/zoomex-php/issues) on GitHub
