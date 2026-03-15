Common issues and solutions.

## Authentication Issues

### "Invalid API key" (10001)

**Cause**: Wrong API key or using testnet key on mainnet.

**Solution**:
```php
// Check environment
$client = Client::make()
    ->withApiKey(env('ZOOMEX_API_KEY'))
    ->withSecretKey(env('ZOOMEX_SECRET_KEY'))
    ->withTestnet(env('ZOOMEX_TESTNET', false));

// Verify .env
ZOOMEX_TESTNET=true  # Use testnet keys
```

### "Invalid signature" (10003)

**Cause**: Wrong secret key or timestamp issue.

**Solution**:
- Verify secret key is correct
- Check system clock is synchronized
- Increase recv window:
```php
$client = Client::make()->withRecvWindow(10000);
```

### "Timestamp expired" (10004)

**Cause**: System clock out of sync.

**Solution**:
```bash
# Linux/Mac
sudo ntpdate -s time.nist.gov

# Windows
w32tm /resync
```

Or increase recv window:
```php
$client = Client::make()->withRecvWindow(60000);
```

## Order Issues

### "Order price out of range" (110001)

**Cause**: Price too far from market.

**Solution**:
```php
// Get current price first
$tickers = $client->market()->getTickers(
    new GetTickersRequest(category: Category::LINEAR, symbol: 'BTCUSDT')
);
$currentPrice = (float)$tickers['list'][0]['lastPrice'];

// Place order near market price
$price = $currentPrice * 0.99; // 1% below
```

### "Insufficient balance" (110003)

**Cause**: Not enough funds.

**Solution**:
```php
// Check balance first
$balance = $client->account()->getWalletBalance(
    new GetWalletBalanceRequest(accountType: AccountType::CONTRACT)
);

$available = (float)$balance['list'][0]['totalAvailableBalance'];
echo "Available: {$available}\n";
```

### "Invalid quantity" (110004)

**Cause**: Qty below min or above max.

**Solution**:
```php
// Get instrument info
$info = $client->market()->getInstrumentsInfo(
    new GetInstrumentsInfoRequest(category: Category::LINEAR, symbol: 'BTCUSDT')
);

$minQty = $info['list'][0]['lotSizeFilter']['minOrderQty'];
$maxQty = $info['list'][0]['lotSizeFilter']['maxOrderQty'];

echo "Min: {$minQty}, Max: {$maxQty}\n";
```

## Connection Issues

### Timeout errors

**Cause**: Slow network or server issues.

**Solution**:
```php
$client = new Client([
    'timeout' => 60,          // Increase timeout
    'connect_timeout' => 15,
]);
```

### SSL/Certificate errors

**Cause**: SSL verification issues.

**Solution**:
```bash
# Update CA certificates
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install ca-certificates

# macOS
brew install ca-certificates
```

## WebSocket Issues

### Connection drops

**Cause**: Network instability or idle timeout.

**Solution**:
```php
// Heartbeat is automatic, but you can reconnect:
function connectWithRetry() {
    try {
        $ws = new WebSocket(['testnet' => true]);
        $ws->subscribeOrderbook('BTCUSDT', 50, $handler);
        $ws->run();
    } catch (\Exception $e) {
        echo "Connection lost, reconnecting...\n";
        sleep(5);
        connectWithRetry();
    }
}
```

### Not receiving updates

**Cause**: Subscription failed or handler error.

**Solution**:
```php
$ws->subscribeOrderbook('BTCUSDT', 50, function ($data) {
    try {
        // Your code
        print_r($data);
    } catch (\Exception $e) {
        error_log("Handler error: {$e->getMessage()}");
        // Don't throw - keep connection alive
    }
});
```

## Laravel Issues

### Class not found

**Cause**: Autoload cache outdated.

**Solution**:
```bash
composer dump-autoload
php artisan clear-compiled
php artisan config:clear
```

### Config not loading

**Cause**: Config cache.

**Solution**:
```bash
php artisan config:clear
php artisan vendor:publish --tag=zoomex-config --force
```

### Facade not working

**Cause**: Service provider not registered.

**Solution**:
```php
// config/app.php
'providers' => [
    Tigusigalpa\Zoomex\ZoomexServiceProvider::class,
],
```

## Performance Issues

### Slow requests

**Cause**: Network latency or rate limiting.

**Solution**:
```php
// Batch requests when possible
$symbols = ['BTCUSDT', 'ETHUSDT'];
$tickers = [];

foreach ($symbols as $symbol) {
    $tickers[$symbol] = $client->market()->getTickers(
        new GetTickersRequest(category: Category::LINEAR, symbol: $symbol)
    );
    usleep(100000); // 100ms delay to avoid rate limit
}
```

### Memory issues

**Cause**: Large responses or memory leaks.

**Solution**:
```php
// Limit response size
$request = new GetOrderHistoryRequest(
    category: Category::LINEAR,
    limit: 50  // Don't fetch too many at once
);

// Use pagination
$cursor = null;
do {
    $response = $client->trade()->getOrderHistory($request);
    processOrders($response['list']);
    unset($response); // Free memory
    
    $cursor = $response['nextPageCursor'] ?? null;
} while ($cursor);
```

## Debugging Tips

### Enable error reporting

```php
error_reporting(E_ALL);
ini_set('display_errors', 1);
```

### Log requests

```php
use Illuminate\Support\Facades\Log;

try {
    $order = $client->trade()->placeOrder($request);
} catch (\Exception $e) {
    Log::error('Request failed', [
        'exception' => get_class($e),
        'message' => $e->getMessage(),
        'request' => $request->toArray(),
        'trace' => $e->getTraceAsString(),
    ]);
}
```

### Test with minimal code

```php
// Minimal test
require 'vendor/autoload.php';

$client = new \Tigusigalpa\Zoomex\Client();
$time = $client->market()->getServerTime();
var_dump($time);
```

## Getting Help

If you're still stuck:

1. Check [FAQ](FAQ)
2. Review [Code Examples](Code-Examples)
3. Search [GitHub Issues](https://github.com/tigusigalpa/zoomex-php/issues)
4. Open a new issue with:
   - PHP version
   - Library version
   - Minimal code to reproduce
   - Full error message
   - What you've tried

## Next Steps

- [FAQ](FAQ) - Common questions
- [Error Handling](Error-Handling) - Handle errors properly
- [Code Examples](Code-Examples) - Working examples
