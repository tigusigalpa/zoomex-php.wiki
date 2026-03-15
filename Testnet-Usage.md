Test your trading strategies safely with Zoomex testnet.

## What is Testnet?

Testnet is a sandbox environment that mirrors production but uses fake money. Perfect for:
- Testing trading strategies
- Learning the API
- Debugging code
- Testing new features

## Getting Testnet Credentials

1. Visit [Zoomex Testnet](https://testnet.zoomex.com/)
2. Create a testnet account (separate from mainnet)
3. Get testnet funds from faucet
4. Create testnet API keys

## Configuration

### Laravel

`.env`:
```env
ZOOMEX_TESTNET=true
ZOOMEX_API_KEY=your_testnet_api_key
ZOOMEX_SECRET_KEY=your_testnet_secret_key
```

### Standalone

```php
use Tigusigalpa\Zoomex\Client;

$client = Client::make()
    ->withApiKey('testnet_api_key')
    ->withSecretKey('testnet_secret_key')
    ->withTestnet(true);  // Important!
```

## Testnet vs Mainnet

### URLs

**Testnet**:
- REST: `https://api-testnet.zoomex.com`
- WebSocket Public: `wss://stream-testnet.zoomex.com/v5/public/linear`
- WebSocket Private: `wss://stream-testnet.zoomex.com/v3/private`

**Mainnet**:
- REST: `https://api.zoomex.com`
- WebSocket Public: `wss://stream.zoomex.com/v5/public/linear`
- WebSocket Private: `wss://stream.zoomex.com/v3/private`

The client handles this automatically based on `testnet` setting.

### Differences

| Feature | Testnet | Mainnet |
|---------|---------|---------|
| Real money | ❌ No | ✅ Yes |
| API keys | Separate | Separate |
| Rate limits | Same | Same |
| Market data | Real | Real |
| Order execution | Simulated | Real |
| Withdrawals | Disabled | Enabled |

## Testing Workflow

### 1. Start with testnet

```php
// Always test first
$client = Client::make()
    ->withTestnet(true)
    ->withApiKey(env('ZOOMEX_TESTNET_API_KEY'))
    ->withSecretKey(env('ZOOMEX_TESTNET_SECRET_KEY'));
```

### 2. Test basic operations

```php
// Get balance
$balance = $client->account()->getWalletBalance(
    new GetWalletBalanceRequest(accountType: AccountType::CONTRACT)
);

// Place test order
$order = $client->trade()->placeOrder(new PlaceOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    side: OrderSide::BUY,
    orderType: OrderType::MARKET,
    qty: '0.001'
));

echo "Test order placed: {$order['orderId']}\n";
```

### 3. Test error handling

```php
try {
    // Intentionally invalid order
    $order = $client->trade()->placeOrder(new PlaceOrderRequest(
        category: Category::LINEAR,
        symbol: 'BTCUSDT',
        side: OrderSide::BUY,
        orderType: OrderType::LIMIT,
        qty: '0.001',
        price: '1'  // Too low
    ));
} catch (ZoomexApiException $e) {
    echo "Expected error: {$e->retMsg}\n";
}
```

### 4. Test WebSocket

```php
$ws = new WebSocket([
    'api_key' => env('ZOOMEX_TESTNET_API_KEY'),
    'secret_key' => env('ZOOMEX_TESTNET_SECRET_KEY'),
    'testnet' => true,
]);

$ws->subscribePrivateOrders(function ($data) {
    echo "Order update received\n";
});

$ws->run();
```

### 5. Move to production

Only after thorough testing:

```php
// Production
$client = Client::make()
    ->withTestnet(false)  // Switch to mainnet
    ->withApiKey(env('ZOOMEX_API_KEY'))
    ->withSecretKey(env('ZOOMEX_SECRET_KEY'));
```

## Environment Switching

### Dynamic switching

```php
$isTestnet = env('APP_ENV') !== 'production';

$client = Client::make()
    ->withApiKey(
        $isTestnet 
            ? env('ZOOMEX_TESTNET_API_KEY')
            : env('ZOOMEX_API_KEY')
    )
    ->withSecretKey(
        $isTestnet
            ? env('ZOOMEX_TESTNET_SECRET_KEY')
            : env('ZOOMEX_SECRET_KEY')
    )
    ->withTestnet($isTestnet);
```

### Config-based

`config/zoomex.php`:
```php
return [
    'testnet' => env('ZOOMEX_TESTNET', env('APP_ENV') !== 'production'),
    'api_key' => env('ZOOMEX_TESTNET')
        ? env('ZOOMEX_TESTNET_API_KEY')
        : env('ZOOMEX_API_KEY'),
    'secret_key' => env('ZOOMEX_TESTNET')
        ? env('ZOOMEX_TESTNET_SECRET_KEY')
        : env('ZOOMEX_SECRET_KEY'),
];
```

### Multiple clients

```php
class TradingService
{
    private Client $testClient;
    private Client $prodClient;
    
    public function __construct()
    {
        $this->testClient = Client::make()
            ->withTestnet(true)
            ->withApiKey(env('ZOOMEX_TESTNET_API_KEY'))
            ->withSecretKey(env('ZOOMEX_TESTNET_SECRET_KEY'));
            
        $this->prodClient = Client::make()
            ->withTestnet(false)
            ->withApiKey(env('ZOOMEX_API_KEY'))
            ->withSecretKey(env('ZOOMEX_SECRET_KEY'));
    }
    
    public function getClient(): Client
    {
        return env('APP_ENV') === 'production'
            ? $this->prodClient
            : $this->testClient;
    }
}
```

## Testing Strategies

### Unit tests

```php
use Tests\TestCase;

class TradingTest extends TestCase
{
    private Client $client;
    
    protected function setUp(): void
    {
        parent::setUp();
        
        $this->client = Client::make()
            ->withTestnet(true)
            ->withApiKey(env('ZOOMEX_TESTNET_API_KEY'))
            ->withSecretKey(env('ZOOMEX_TESTNET_SECRET_KEY'));
    }
    
    public function test_can_place_order()
    {
        $order = $this->client->trade()->placeOrder(new PlaceOrderRequest(
            category: Category::LINEAR,
            symbol: 'BTCUSDT',
            side: OrderSide::BUY,
            orderType: OrderType::MARKET,
            qty: '0.001'
        ));
        
        $this->assertArrayHasKey('orderId', $order);
    }
}
```

### Integration tests

```php
public function test_full_trading_flow()
{
    // Place order
    $order = $this->client->trade()->placeOrder($request);
    $orderId = $order['orderId'];
    
    // Check order exists
    $orders = $this->client->trade()->getOpenOrders(
        new GetOpenOrdersRequest(category: Category::LINEAR)
    );
    
    $found = collect($orders['list'])->firstWhere('orderId', $orderId);
    $this->assertNotNull($found);
    
    // Cancel order
    $this->client->trade()->cancelOrder(new CancelOrderRequest(
        category: Category::LINEAR,
        symbol: 'BTCUSDT',
        orderId: $orderId
    ));
}
```

## Best Practices

### 1. Always test first

```php
// ❌ Bad - straight to production
$client = Client::make()->withTestnet(false);

// ✅ Good - test first
$client = Client::make()->withTestnet(true);
// ... thorough testing ...
// Then switch to production
```

### 2. Use separate API keys

Never use production keys on testnet or vice versa.

### 3. Test edge cases

```php
// Test insufficient balance
// Test invalid prices
// Test network errors
// Test rate limits
```

### 4. Monitor testnet performance

Testnet may be slower than production. Don't rely on testnet latency for production estimates.

### 5. Reset testnet data

Periodically clear testnet orders and positions to start fresh.

## Limitations

### What testnet can't test

- **Real slippage** - Testnet execution is simulated
- **Real liquidity** - Order book may differ
- **Production load** - Different server capacity
- **Withdrawals** - Disabled on testnet

### What testnet can test

- API integration
- Order logic
- Error handling
- WebSocket connections
- Trading strategies (basic)

## Troubleshooting

### "Invalid API key" on testnet

Make sure you're using testnet credentials:
```php
$client = Client::make()
    ->withTestnet(true)  // Must be true
    ->withApiKey('testnet_key');  // Not production key
```

### Testnet funds

Get free testnet funds from the faucet on testnet.zoomex.com.

### Different behavior

If testnet behaves differently than expected, it may be due to:
- Simulated execution
- Different liquidity
- Server differences

Always verify on production with small amounts first.

## Next Steps

- [Configuration](Configuration) - Set up testnet
- [Quick Start Guide](Quick-Start-Guide) - First testnet order
- [Trading API](Trading-API) - Trading operations
