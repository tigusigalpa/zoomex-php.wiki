Complete guide to using the Zoomex REST API with the PHP client.

## Table of Contents

- [Basic Concepts](#basic-concepts)
- [Making Requests](#making-requests)
- [Request DTOs](#request-dtos)
- [Response Handling](#response-handling)
- [Authentication](#authentication)
- [Best Practices](#best-practices)

## Basic Concepts

### Service Architecture

The client is organized into five main services:

```php
$client->market()    // Market data (public)
$client->trade()     // Trading operations (private)
$client->position()  // Position management (private)
$client->account()   // Account information (private)
$client->asset()     // Asset operations (private)
```

### Public vs Private Endpoints

**Public Endpoints** - No authentication required:
- Market data (tickers, orderbook, klines)
- Instrument information
- Funding rates
- Public trade history

**Private Endpoints** - Require API credentials:
- Trading (place, cancel orders)
- Position management
- Account balance
- Asset transfers and withdrawals

## Making Requests

### Basic Request Pattern

All requests follow this pattern:

1. Create a request DTO
2. Call the appropriate service method
3. Handle the response

```php
use Tigusigalpa\Zoomex\Client;
use Tigusigalpa\Zoomex\DTO\Market\GetTickersRequest;
use Tigusigalpa\Zoomex\Enums\Category;

$client = new Client();

// 1. Create request DTO
$request = new GetTickersRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT'
);

// 2. Call service method
$response = $client->market()->getTickers($request);

// 3. Handle response
foreach ($response['list'] as $ticker) {
    echo "Price: {$ticker['lastPrice']}\n";
}
```

### GET Requests

GET requests pass parameters as query strings:

```php
use Tigusigalpa\Zoomex\DTO\Market\GetKlineRequest;
use Tigusigalpa\Zoomex\Enums\Category;
use Tigusigalpa\Zoomex\Enums\Interval;

$request = new GetKlineRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    interval: Interval::ONE_HOUR,
    limit: 100
);

$klines = $client->market()->getKline($request);
```

### POST Requests

POST requests send data as JSON body:

```php
use Tigusigalpa\Zoomex\DTO\Trade\PlaceOrderRequest;
use Tigusigalpa\Zoomex\Enums\Category;
use Tigusigalpa\Zoomex\Enums\OrderSide;
use Tigusigalpa\Zoomex\Enums\OrderType;

$request = new PlaceOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    side: OrderSide::BUY,
    orderType: OrderType::MARKET,
    qty: '0.001'
);

$order = $client->trade()->placeOrder($request);
```

## Request DTOs

### What are DTOs?

DTOs (Data Transfer Objects) are type-safe classes that represent API requests. They provide:

- **Type safety** - Compile-time checking
- **Auto-completion** - IDE support
- **Validation** - Required parameters enforced
- **Documentation** - PHPDoc annotations

### Creating DTOs

DTOs use constructor promotion for clean syntax:

```php
use Tigusigalpa\Zoomex\DTO\Trade\PlaceOrderRequest;

$request = new PlaceOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    side: OrderSide::BUY,
    orderType: OrderType::LIMIT,
    qty: '0.01',
    price: '50000',
    timeInForce: TimeInForce::GTC,
    orderLinkId: 'my-order-123',  // Optional
    takeProfit: '55000',           // Optional
    stopLoss: '48000'              // Optional
);
```

### Optional Parameters

Optional parameters default to `null` and are omitted from the request:

```php
// Minimal request
$request = new GetTickersRequest(
    category: Category::LINEAR
);

// With optional symbol
$request = new GetTickersRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT'
);
```

### DTO to Array Conversion

DTOs automatically convert to arrays for the API:

```php
$request = new GetKlineRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    interval: Interval::ONE_HOUR
);

// Internally calls:
$array = $request->toArray();
// Result: ['category' => 'linear', 'symbol' => 'BTCUSDT', 'interval' => '60']
```

## Response Handling

### Response Structure

All responses follow this structure:

```php
[
    'retCode' => 0,           // 0 = success
    'retMsg' => 'OK',         // Status message
    'result' => [...],        // Actual data
    'retExtInfo' => [...],    // Extended info
    'time' => 1234567890      // Server timestamp
]
```

The client automatically extracts the `result` field:

```php
// API returns: {'retCode': 0, 'retMsg': 'OK', 'result': {'list': [...]}}
// Client returns: {'list': [...]}
$response = $client->market()->getTickers($request);
```

### Accessing Response Data

```php
$tickers = $client->market()->getTickers($request);

// Access list
foreach ($tickers['list'] as $ticker) {
    echo $ticker['symbol'];
    echo $ticker['lastPrice'];
}

// Check if data exists
if (isset($tickers['list']) && !empty($tickers['list'])) {
    $firstTicker = $tickers['list'][0];
}
```

### Pagination

Many endpoints support pagination:

```php
$cursor = null;
$allOrders = [];

do {
    $request = new GetOrderHistoryRequest(
        category: Category::LINEAR,
        limit: 50,
        cursor: $cursor
    );
    
    $response = $client->trade()->getOrderHistory($request);
    $allOrders = array_merge($allOrders, $response['list']);
    
    // Get next page cursor
    $cursor = $response['nextPageCursor'] ?? null;
    
} while ($cursor !== null && $cursor !== '');

echo "Total orders: " . count($allOrders);
```

## Authentication

### How Authentication Works

Private endpoints require HMAC-SHA256 signed requests:

1. Client generates timestamp
2. Creates signature string: `timestamp + apiKey + recvWindow + queryString`
3. Signs with HMAC-SHA256 using secret key
4. Adds headers to request

This is **automatic** - you don't need to do anything!

### Required Headers

The client automatically adds these headers for private endpoints:

```
X-BAPI-API-KEY: your_api_key
X-BAPI-SIGN: generated_signature
X-BAPI-SIGN-TYPE: 2
X-BAPI-TIMESTAMP: 1234567890000
X-BAPI-RECV-WINDOW: 5000
Content-Type: application/json
```

### Public Endpoints

Public endpoints don't require authentication:

```php
// No API key needed
$client = new Client();

$serverTime = $client->market()->getServerTime();
$tickers = $client->market()->getTickers($request);
$orderbook = $client->market()->getOrderbook($request);
```

### Private Endpoints

Private endpoints require API credentials:

```php
// API key required
$client = Client::make()
    ->withApiKey('your_api_key')
    ->withSecretKey('your_secret_key');

$balance = $client->account()->getWalletBalance($request);
$positions = $client->position()->getPositionInfo($request);
$order = $client->trade()->placeOrder($request);
```

## Best Practices

### 1. Reuse Client Instance

Create one client and reuse it:

```php
// ✅ Good - Reuse client
$client = new Client([...]);

$tickers = $client->market()->getTickers($request1);
$orderbook = $client->market()->getOrderbook($request2);
$balance = $client->account()->getWalletBalance($request3);

// ❌ Bad - Creating multiple clients
$client1 = new Client([...]);
$tickers = $client1->market()->getTickers($request);

$client2 = new Client([...]);
$orderbook = $client2->market()->getOrderbook($request);
```

### 2. Use Type-Safe Enums

Always use enums instead of strings:

```php
// ✅ Good - Type-safe
use Tigusigalpa\Zoomex\Enums\Category;
use Tigusigalpa\Zoomex\Enums\OrderSide;

$request = new PlaceOrderRequest(
    category: Category::LINEAR,
    side: OrderSide::BUY,
    // ...
);

// ❌ Bad - String values (won't work)
$request = new PlaceOrderRequest(
    category: 'linear',  // Error!
    side: 'Buy',         // Error!
    // ...
);
```

### 3. Handle Errors Properly

Always wrap API calls in try-catch:

```php
use Tigusigalpa\Zoomex\Exceptions\ZoomexApiException;
use Tigusigalpa\Zoomex\Exceptions\ZoomexRequestException;

try {
    $order = $client->trade()->placeOrder($request);
    echo "Order placed: {$order['orderId']}\n";
    
} catch (ZoomexApiException $e) {
    // API returned an error
    echo "API Error [{$e->retCode}]: {$e->retMsg}\n";
    
    // Check specific error codes
    if ($e->retCode === 10001) {
        echo "Invalid API key\n";
    }
    
} catch (ZoomexRequestException $e) {
    // HTTP request failed
    echo "Request failed: {$e->getMessage()}\n";
    echo "URL: {$e->requestUrl}\n";
}
```

### 4. Validate Input Data

Validate data before creating requests:

```php
function placeOrder(string $symbol, string $qty, string $price): array
{
    // Validate inputs
    if (empty($symbol)) {
        throw new \InvalidArgumentException('Symbol is required');
    }
    
    if (!is_numeric($qty) || (float)$qty <= 0) {
        throw new \InvalidArgumentException('Invalid quantity');
    }
    
    if (!is_numeric($price) || (float)$price <= 0) {
        throw new \InvalidArgumentException('Invalid price');
    }
    
    // Create and execute request
    $request = new PlaceOrderRequest(
        category: Category::LINEAR,
        symbol: $symbol,
        side: OrderSide::BUY,
        orderType: OrderType::LIMIT,
        qty: $qty,
        price: $price
    );
    
    return $this->client->trade()->placeOrder($request);
}
```

### 5. Use Dependency Injection

In Laravel, inject the client:

```php
use Tigusigalpa\Zoomex\Contracts\ClientInterface;

class TradingService
{
    public function __construct(
        private ClientInterface $zoomex
    ) {}
    
    public function getBalance(): array
    {
        $request = new GetWalletBalanceRequest(
            accountType: AccountType::CONTRACT
        );
        
        return $this->zoomex->account()->getWalletBalance($request);
    }
}
```

### 6. Log API Calls

Log important operations:

```php
use Illuminate\Support\Facades\Log;

try {
    $order = $client->trade()->placeOrder($request);
    
    Log::info('Order placed', [
        'order_id' => $order['orderId'],
        'symbol' => $request->symbol,
        'side' => $request->side->value,
        'qty' => $request->qty,
    ]);
    
} catch (ZoomexApiException $e) {
    Log::error('Order failed', [
        'error_code' => $e->retCode,
        'error_msg' => $e->retMsg,
        'symbol' => $request->symbol,
    ]);
}
```

### 7. Handle Rate Limits

Implement rate limiting:

```php
use Illuminate\Support\Facades\RateLimiter;

$executed = RateLimiter::attempt(
    'zoomex-api',
    $perMinute = 100,
    function() use ($client, $request) {
        return $client->trade()->placeOrder($request);
    }
);

if (!$executed) {
    throw new \Exception('Rate limit exceeded');
}
```

### 8. Use Testnet for Development

Always test with testnet first:

```php
// Development
$client = Client::make()
    ->withTestnet(true)
    ->withApiKey(env('ZOOMEX_TESTNET_API_KEY'))
    ->withSecretKey(env('ZOOMEX_TESTNET_SECRET_KEY'));

// Production (only after thorough testing)
$client = Client::make()
    ->withTestnet(false)
    ->withApiKey(env('ZOOMEX_API_KEY'))
    ->withSecretKey(env('ZOOMEX_SECRET_KEY'));
```

## Common Patterns

### Batch Operations

Process multiple operations:

```php
$symbols = ['BTCUSDT', 'ETHUSDT', 'SOLUSDT'];
$tickers = [];

foreach ($symbols as $symbol) {
    $request = new GetTickersRequest(
        category: Category::LINEAR,
        symbol: $symbol
    );
    
    $response = $client->market()->getTickers($request);
    $tickers[$symbol] = $response['list'][0] ?? null;
}
```

### Conditional Requests

Build requests conditionally:

```php
$request = new GetOrderHistoryRequest(
    category: Category::LINEAR,
    symbol: $symbol ?? null,
    startTime: $startTime ?? null,
    endTime: $endTime ?? null,
    limit: $limit ?? 50
);

$orders = $client->trade()->getOrderHistory($request);
```

### Response Transformation

Transform responses to custom objects:

```php
class Ticker
{
    public function __construct(
        public string $symbol,
        public float $lastPrice,
        public float $volume24h
    ) {}
    
    public static function fromArray(array $data): self
    {
        return new self(
            symbol: $data['symbol'],
            lastPrice: (float)$data['lastPrice'],
            volume24h: (float)$data['volume24h']
        );
    }
}

$response = $client->market()->getTickers($request);
$tickers = array_map(
    fn($data) => Ticker::fromArray($data),
    $response['list']
);
```

## Next Steps

- **[Market Data API](Market-Data-API)** - Market data endpoints
- **[Trading API](Trading-API)** - Trading operations
- **[Position Management](Position-Management)** - Position control
- **[Error Handling](Error-Handling)** - Error handling guide
- **[Code Examples](Code-Examples)** - More examples

## See Also

- [Authentication](Authentication) - Request signing details
- [DTOs Reference](DTOs-Reference) - All available DTOs
- [Enums Reference](Enums-Reference) - All available enums
