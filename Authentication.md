How HMAC-SHA256 signing works and security best practices.

## How It Works

All private endpoints require HMAC-SHA256 signed requests. The client handles this automatically.

### Signature Generation

The signature is created from:
```
timestamp + apiKey + recvWindow + queryString (or JSON body)
```

Then signed with your secret key using HMAC-SHA256.

### Example

```php
$timestamp = time() * 1000;  // milliseconds
$apiKey = 'your_api_key';
$recvWindow = 5000;
$queryString = 'category=linear&symbol=BTCUSDT';

$message = $timestamp . $apiKey . $recvWindow . $queryString;
$signature = hash_hmac('sha256', $message, $secretKey);
```

The client does this automatically for every private request.

### Request Headers

```
X-BAPI-API-KEY: your_api_key
X-BAPI-SIGN: generated_signature
X-BAPI-SIGN-TYPE: 2
X-BAPI-TIMESTAMP: 1234567890000
X-BAPI-RECV-WINDOW: 5000
Content-Type: application/json
```

## Receive Window

The receive window determines how long a request is valid.

```php
// Default: 5000ms (5 seconds)
$client = Client::make()->withRecvWindow(5000);

// Increase for slower connections
$client = Client::make()->withRecvWindow(10000);

// Maximum: 60000ms (60 seconds)
$client = Client::make()->withRecvWindow(60000);
```

**Why it matters**: If your system clock is off or network is slow, requests may fail with "timestamp expired" error.

## API Key Permissions

When creating API keys on Zoomex:

- **Read** - View account data (balance, positions, orders)
- **Trade** - Place and cancel orders
- **Withdraw** - Withdraw funds

Set minimum required permissions:

```php
// Read-only bot
// Permissions: Read only

// Trading bot
// Permissions: Read + Trade

// Full access
// Permissions: Read + Trade + Withdraw
```

## Security Best Practices

### 1. Never hardcode credentials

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

### 2. Use environment variables

`.env`:
```env
ZOOMEX_API_KEY=your_api_key
ZOOMEX_SECRET_KEY=your_secret_key
```

Never commit `.env` to git:
```gitignore
.env
.env.*
```

### 3. Separate testnet and production keys

```env
# Testnet
ZOOMEX_TESTNET_API_KEY=testnet_key
ZOOMEX_TESTNET_SECRET_KEY=testnet_secret

# Production
ZOOMEX_API_KEY=production_key
ZOOMEX_SECRET_KEY=production_secret
```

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

### 4. Restrict API key by IP

In Zoomex dashboard, whitelist your server IPs:
```
123.45.67.89
234.56.78.90
```

### 5. Rotate keys regularly

Change API keys every 3-6 months or immediately if compromised.

### 6. Monitor API usage

Check for suspicious activity:
- Unexpected orders
- Unknown IP addresses
- High request volume

### 7. Use read-only keys for monitoring

```php
// Monitoring bot - read-only key
$monitor = new Client([
    'api_key' => env('ZOOMEX_READONLY_KEY'),
    'secret_key' => env('ZOOMEX_READONLY_SECRET'),
]);

// Only fetch data, can't trade
$balance = $monitor->account()->getWalletBalance($request);
```

### 8. Secure secret storage

For production:
- Use Laravel's encrypted environment variables
- Use AWS Secrets Manager or similar
- Use HashiCorp Vault

```php
// Laravel encrypted env
$client = new Client([
    'api_key' => decrypt(env('ENCRYPTED_API_KEY')),
    'secret_key' => decrypt(env('ENCRYPTED_SECRET_KEY')),
]);
```

### 9. Validate before signing

```php
function validateRequest($request): void
{
    if (empty($request->symbol)) {
        throw new \InvalidArgumentException('Symbol required');
    }
    
    if (!is_numeric($request->qty) || (float)$request->qty <= 0) {
        throw new \InvalidArgumentException('Invalid quantity');
    }
}

validateRequest($request);
$order = $client->trade()->placeOrder($request);
```

### 10. Log security events

```php
use Illuminate\Support\Facades\Log;

try {
    $order = $client->trade()->placeOrder($request);
    
    Log::info('Order placed', [
        'order_id' => $order['orderId'],
        'symbol' => $request->symbol,
        'ip' => request()->ip(),
        'user_id' => auth()->id(),
    ]);
} catch (ZoomexApiException $e) {
    Log::warning('Order failed', [
        'error_code' => $e->retCode,
        'error_msg' => $e->retMsg,
        'ip' => request()->ip(),
    ]);
}
```

## Common Issues

### "Invalid signature" error

**Causes**:
- Wrong secret key
- System clock out of sync
- Character encoding issues

**Solutions**:
```bash
# Sync system clock
sudo ntpdate -s time.nist.gov

# Check secret key
echo $ZOOMEX_SECRET_KEY
```

### "Timestamp expired" error

**Causes**:
- System clock drift
- Network latency
- Small recv window

**Solutions**:
```php
// Increase recv window
$client = Client::make()->withRecvWindow(10000);

// Sync system clock
// Linux: sudo ntpdate -s time.nist.gov
// Windows: w32tm /resync
```

### "Invalid API key" error

**Causes**:
- Wrong API key
- Using testnet key on mainnet (or vice versa)
- API key deleted or expired

**Solutions**:
```php
// Verify environment
$client = Client::make()
    ->withApiKey(env('ZOOMEX_API_KEY'))
    ->withTestnet(env('ZOOMEX_TESTNET', false));

// Check .env
ZOOMEX_TESTNET=true  # Match key environment
```

## Testing Authentication

### Test signature generation

```php
$client = new Client([
    'api_key' => 'test_key',
    'secret_key' => 'test_secret',
    'recv_window' => 5000,
]);

$reflection = new ReflectionClass($client);
$method = $reflection->getMethod('generateSignature');
$method->setAccessible(true);

$timestamp = 1234567890000;
$queryString = 'category=linear&symbol=BTCUSDT';

$signature = $method->invoke($client, $timestamp, $queryString);

echo "Signature: {$signature}\n";
```

### Verify credentials work

```php
try {
    $balance = $client->account()->getWalletBalance(
        new GetWalletBalanceRequest(accountType: AccountType::CONTRACT)
    );
    echo "Authentication successful!\n";
} catch (ZoomexApiException $e) {
    if ($e->retCode === 10001) {
        echo "Invalid API key\n";
    } elseif ($e->retCode === 10003) {
        echo "Invalid signature\n";
    }
}
```

## Next Steps

- [Configuration](Configuration) - Set up credentials
- [Security best practices](https://zoomexglobal.github.io/docs/v3/intro)
- [Testnet Usage](Testnet-Usage) - Test safely
