# Frequently Asked Questions (FAQ)

Common questions and answers about the Zoomex PHP Client.

## General Questions

### What is the Zoomex PHP Client?

The Zoomex PHP Client is a production-ready library for integrating with the Zoomex cryptocurrency exchange API v3. It provides complete REST and WebSocket support for trading, market data, and account management.

### Which PHP versions are supported?

PHP 8.1, 8.2, and 8.3 are officially supported.

### Which Laravel versions are supported?

Laravel 9.x, 10.x, 11.x, and 12.x are supported.

### Can I use this without Laravel?

Yes! The library works perfectly as a standalone PHP package.

### Is this library official?

No, this is a community-maintained library. It's not officially endorsed by Zoomex, but it follows their official API documentation.

### Is it production-ready?

Yes! The library includes:
- Comprehensive test coverage
- PSR-12 compliance
- Proper error handling
- Type safety with PHP 8.1+ features

## Installation & Setup

### How do I install the package?

```bash
composer require tigusigalpa/zoomex-php
```

### Do I need API credentials?

- **Public endpoints** (market data): No credentials needed
- **Private endpoints** (trading, account): Yes, API key and secret required

### How do I get API credentials?

1. Log in to [Zoomex](https://www.zoomex.com/)
2. Go to API Management
3. Create a new API key
4. Set appropriate permissions
5. Save your API key and secret securely

### Where should I store my API credentials?

Use environment variables:

```env
ZOOMEX_API_KEY=your_key
ZOOMEX_SECRET_KEY=your_secret
```

**Never** commit credentials to version control!

## Configuration

### How do I switch between testnet and mainnet?

```php
// Testnet
$client = Client::make()->withTestnet(true);

// Mainnet
$client = Client::make()->withTestnet(false);
```

### Can I use multiple API keys?

Yes, create separate client instances:

```php
$client1 = new Client(['api_key' => $key1, 'secret_key' => $secret1]);
$client2 = new Client(['api_key' => $key2, 'secret_key' => $secret2]);
```

### How do I increase timeout values?

```php
$client = new Client([
    'timeout' => 60,          // 60 seconds
    'connect_timeout' => 15,  // 15 seconds
]);
```

## Usage

### How do I make my first API call?

```php
use Tigusigalpa\Zoomex\Client;

$client = new Client();
$serverTime = $client->market()->getServerTime();
print_r($serverTime);
```

### Why am I getting "Invalid API key" errors?

Check:
1. API key is correct
2. Using correct environment (testnet vs mainnet)
3. API key has required permissions
4. API key hasn't been deleted or expired

### How do I handle pagination?

```php
$cursor = null;
$allData = [];

do {
    $request = new GetOrderHistoryRequest(
        category: Category::LINEAR,
        cursor: $cursor,
        limit: 50
    );
    
    $response = $client->trade()->getOrderHistory($request);
    $allData = array_merge($allData, $response['list']);
    
    $cursor = $response['nextPageCursor'] ?? null;
} while ($cursor);
```

### How do I place a market order?

```php
use Tigusigalpa\Zoomex\DTO\Trade\PlaceOrderRequest;
use Tigusigalpa\Zoomex\Enums\{Category, OrderSide, OrderType};

$request = new PlaceOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    side: OrderSide::BUY,
    orderType: OrderType::MARKET,
    qty: '0.001'
);

$order = $client->trade()->placeOrder($request);
```

### How do I place a limit order?

```php
$request = new PlaceOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    side: OrderSide::BUY,
    orderType: OrderType::LIMIT,
    qty: '0.001',
    price: '50000',
    timeInForce: TimeInForce::GTC
);

$order = $client->trade()->placeOrder($request);
```

## WebSocket

### How do I use WebSocket?

```php
use Tigusigalpa\Zoomex\WebSocket;

$ws = new WebSocket(['testnet' => true]);

$ws->subscribeOrderbook('BTCUSDT', 50, function ($data) {
    echo "Orderbook update\n";
});

$ws->run();
```

### Can I subscribe to multiple topics?

Yes:

```php
$ws->subscribe([
    'orderbook.50.BTCUSDT',
    'publicTrade.BTCUSDT',
    'tickers.BTCUSDT',
], function ($data) {
    // Handle updates
});
```

### How do I stop the WebSocket?

```php
$ws->subscribeOrderbook('BTCUSDT', 50, function ($data) use ($ws) {
    static $count = 0;
    if (++$count >= 100) {
        $ws->close();
    }
});
```

### Do I need authentication for WebSocket?

- **Public channels**: No
- **Private channels**: Yes (orders, positions, wallet)

## Errors & Debugging

### What's the difference between the two exception types?

- `ZoomexApiException`: API returned an error (retCode !== 0)
- `ZoomexRequestException`: HTTP request failed (network, timeout, etc.)

### How do I debug API calls?

Enable error reporting and catch exceptions:

```php
try {
    $result = $client->market()->getTickers($request);
} catch (ZoomexApiException $e) {
    echo "API Error: {$e->retCode} - {$e->retMsg}\n";
    print_r($e->retExtInfo);
} catch (ZoomexRequestException $e) {
    echo "Request Error: {$e->getMessage()}\n";
    echo "URL: {$e->requestUrl}\n";
    echo "Method: {$e->requestMethod}\n";
}
```

### Why am I getting "Timestamp expired" errors?

1. Check your system clock is synchronized
2. Increase `recv_window`:
   ```php
   $client = Client::make()->withRecvWindow(10000);
   ```
3. Verify server timezone is correct

### How do I check if an order was placed successfully?

Check the response:

```php
try {
    $order = $client->trade()->placeOrder($request);
    echo "Success! Order ID: {$order['orderId']}\n";
} catch (ZoomexApiException $e) {
    echo "Failed: {$e->retMsg}\n";
}
```

## Laravel Integration

### How do I use the Facade?

```php
use Tigusigalpa\Zoomex\Facades\Zoomex;

$balance = Zoomex::account()->getWalletBalance($request);
```

### How do I inject the client?

```php
use Tigusigalpa\Zoomex\Contracts\ClientInterface;

class TradingController extends Controller
{
    public function __construct(
        private ClientInterface $zoomex
    ) {}
    
    public function index()
    {
        $tickers = $this->zoomex->market()->getTickers($request);
        return view('trading', compact('tickers'));
    }
}
```

### How do I publish the config?

```bash
php artisan vendor:publish --tag=zoomex-config
```

## Performance

### How many requests can I make per second?

See [Rate Limits](Rate-Limits) for details. Generally:
- Public endpoints: Higher limits
- Private endpoints: Lower limits

### Should I reuse the client instance?

Yes! Create one client and reuse it:

```php
// ✅ Good
$client = new Client([...]);
$tickers = $client->market()->getTickers($request1);
$orderbook = $client->market()->getOrderbook($request2);

// ❌ Bad
$client1 = new Client([...]);
$tickers = $client1->market()->getTickers($request);
$client2 = new Client([...]);
$orderbook = $client2->market()->getOrderbook($request);
```

### How do I optimize WebSocket performance?

1. Buffer updates instead of processing each one
2. Use separate handlers for different topics
3. Limit number of subscriptions
4. Process data asynchronously

## Security

### How is authentication handled?

The client automatically signs requests using HMAC-SHA256. You just provide your API key and secret.

### Is it safe to use in production?

Yes, if you follow best practices:
- Store credentials in environment variables
- Use HTTPS (automatic)
- Validate all input data
- Handle errors properly
- Test thoroughly on testnet first

### Should I use different keys for testnet and production?

Yes! Always use separate API keys:

```env
# Testnet
ZOOMEX_TESTNET_API_KEY=testnet_key
ZOOMEX_TESTNET_SECRET_KEY=testnet_secret

# Production
ZOOMEX_API_KEY=production_key
ZOOMEX_SECRET_KEY=production_secret
```

## Testing

### How do I test without real money?

Use testnet:

```php
$client = Client::make()->withTestnet(true);
```

Get testnet credentials from [Zoomex Testnet](https://testnet.zoomex.com/).

### How do I run the test suite?

```bash
composer test
```

### How do I mock API calls in tests?

Use PHPUnit or Pest mocking:

```php
use Mockery;
use Tigusigalpa\Zoomex\Client;

$client = Mockery::mock(Client::class);
$client->shouldReceive('market->getTickers')
    ->andReturn(['list' => [...]]);
```

## Troubleshooting

### "Class not found" errors

Run:
```bash
composer dump-autoload
```

### "Call to undefined method"

Make sure you're using the correct service:
- `$client->market()` - Market data
- `$client->trade()` - Trading
- `$client->position()` - Positions
- `$client->account()` - Account
- `$client->asset()` - Assets

### WebSocket not receiving updates

Check:
1. Subscription was successful
2. Handler is being called
3. Event loop is running (`$ws->run()`)
4. No errors in handler

### Still having issues?

1. Check [Troubleshooting](Troubleshooting) guide
2. Review [Code Examples](Code-Examples)
3. Open an [issue](https://github.com/tigusigalpa/zoomex-php/issues) on GitHub

## Contributing

### How can I contribute?

See [CONTRIBUTING.md](https://github.com/tigusigalpa/zoomex-php/blob/main/CONTRIBUTING.md) for guidelines.

### I found a bug, what should I do?

1. Check if it's already reported
2. Create a detailed bug report with:
   - PHP version
   - Library version
   - Code to reproduce
   - Expected vs actual behavior

### Can I add new features?

Yes! Submit a pull request with:
- Tests for new features
- Updated documentation
- PSR-12 compliant code

## Additional Resources

- [Official Zoomex API Docs](https://zoomexglobal.github.io/docs/v3/intro)
- [GitHub Repository](https://github.com/tigusigalpa/zoomex-php)
- [Packagist Page](https://packagist.org/packages/tigusigalpa/zoomex-php)
- [Issue Tracker](https://github.com/tigusigalpa/zoomex-php/issues)

---

**Didn't find your answer?** Open an issue on [GitHub](https://github.com/tigusigalpa/zoomex-php/issues) or check the [Troubleshooting](Troubleshooting) guide.
