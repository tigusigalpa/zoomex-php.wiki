Handle errors and exceptions properly.

## Exception Types

### ZoomexApiException

Thrown when API returns an error (`retCode !== 0`).

```php
use Tigusigalpa\Zoomex\Exceptions\ZoomexApiException;

try {
    $order = $client->trade()->placeOrder($request);
} catch (ZoomexApiException $e) {
    echo "Error code: {$e->retCode}\n";
    echo "Error message: {$e->retMsg}\n";
    print_r($e->retExtInfo);
}
```

### ZoomexRequestException

Thrown when HTTP request fails (network, timeout, etc.).

```php
use Tigusigalpa\Zoomex\Exceptions\ZoomexRequestException;

try {
    $order = $client->trade()->placeOrder($request);
} catch (ZoomexRequestException $e) {
    echo "Request failed: {$e->getMessage()}\n";
    echo "URL: {$e->requestUrl}\n";
    echo "Method: {$e->requestMethod}\n";
}
```

## Common Error Codes

| Code | Meaning | Solution |
|------|---------|----------|
| 10001 | Invalid API key | Check credentials |
| 10003 | Invalid signature | Check secret key |
| 10004 | Invalid timestamp | Sync system clock |
| 110001 | Order price out of range | Adjust price |
| 110003 | Insufficient balance | Add funds |
| 110004 | Invalid quantity | Check min/max qty |
| 110007 | Order not found | Verify order ID |
| 110017 | Position not found | Check symbol |

## Error Handling Patterns

### Basic try-catch

```php
use Tigusigalpa\Zoomex\Exceptions\{ZoomexApiException, ZoomexRequestException};

try {
    $order = $client->trade()->placeOrder($request);
} catch (ZoomexApiException $e) {
    // API error
    error_log("API error: {$e->retCode} - {$e->retMsg}");
} catch (ZoomexRequestException $e) {
    // Network error
    error_log("Network error: {$e->getMessage()}");
} catch (\Exception $e) {
    // Other errors
    error_log("Unexpected error: {$e->getMessage()}");
}
```

### Match specific errors

```php
try {
    $order = $client->trade()->placeOrder($request);
} catch (ZoomexApiException $e) {
    match ($e->retCode) {
        10001 => throw new \Exception('Invalid API key'),
        10003 => throw new \Exception('Invalid signature'),
        110001 => throw new \Exception('Price out of range'),
        110003 => throw new \Exception('Insufficient balance'),
        110004 => throw new \Exception('Invalid quantity'),
        default => throw $e
    };
}
```

### Retry logic

```php
function placeOrderWithRetry($request, $maxRetries = 3)
{
    $attempt = 0;
    
    while ($attempt < $maxRetries) {
        try {
            return $client->trade()->placeOrder($request);
        } catch (ZoomexRequestException $e) {
            $attempt++;
            if ($attempt >= $maxRetries) throw $e;
            sleep(pow(2, $attempt)); // Exponential backoff
        } catch (ZoomexApiException $e) {
            // Don't retry API errors
            throw $e;
        }
    }
}
```

### Graceful degradation

```php
function getTickerSafe($symbol)
{
    try {
        $tickers = $client->market()->getTickers(
            new GetTickersRequest(category: Category::LINEAR, symbol: $symbol)
        );
        return $tickers['list'][0] ?? null;
    } catch (\Exception $e) {
        error_log("Failed to get ticker: {$e->getMessage()}");
        return null;
    }
}
```

### Laravel exception handling

```php
namespace App\Exceptions;

use Tigusigalpa\Zoomex\Exceptions\ZoomexApiException;

class Handler extends ExceptionHandler
{
    public function register()
    {
        $this->reportable(function (ZoomexApiException $e) {
            \Log::error('Zoomex API error', [
                'code' => $e->retCode,
                'message' => $e->retMsg,
                'extra' => $e->retExtInfo,
            ]);
        });
    }
}
```

## Validation Before Requests

```php
function validateOrderRequest(PlaceOrderRequest $request): void
{
    if (empty($request->symbol)) {
        throw new \InvalidArgumentException('Symbol required');
    }
    
    if (!is_numeric($request->qty) || (float)$request->qty <= 0) {
        throw new \InvalidArgumentException('Invalid quantity');
    }
    
    if ($request->orderType === OrderType::LIMIT) {
        if (!is_numeric($request->price) || (float)$request->price <= 0) {
            throw new \InvalidArgumentException('Invalid price for limit order');
        }
    }
}

try {
    validateOrderRequest($request);
    $order = $client->trade()->placeOrder($request);
} catch (\InvalidArgumentException $e) {
    echo "Validation error: {$e->getMessage()}\n";
}
```

## Logging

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
        'request' => $request->toArray(),
    ]);
}
```

## Debugging

Enable error details:

```php
try {
    $order = $client->trade()->placeOrder($request);
} catch (ZoomexApiException $e) {
    var_dump([
        'retCode' => $e->retCode,
        'retMsg' => $e->retMsg,
        'retExtInfo' => $e->retExtInfo,
        'trace' => $e->getTraceAsString(),
    ]);
}
```

## Next Steps

- [FAQ](FAQ) - Common issues
- [Troubleshooting](Troubleshooting) - Debug problems
- [Code Examples](Code-Examples) - See examples
