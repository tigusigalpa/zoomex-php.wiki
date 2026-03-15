Complete guide to using Zoomex PHP Client with Laravel.

## Installation

```bash
composer require tigusigalpa/zoomex-php
```

The package auto-registers via Laravel's package discovery.

## Configuration

### Publish config

```bash
php artisan vendor:publish --tag=zoomex-config
```

This creates `config/zoomex.php`:

```php
return [
    'api_key' => env('ZOOMEX_API_KEY', ''),
    'secret_key' => env('ZOOMEX_SECRET_KEY', ''),
    'testnet' => env('ZOOMEX_TESTNET', false),
    'recv_window' => env('ZOOMEX_RECV_WINDOW', 5000),
    'timeout' => env('ZOOMEX_TIMEOUT', 30),
    'connect_timeout' => env('ZOOMEX_CONNECT_TIMEOUT', 10),
];
```

### Environment variables

`.env`:
```env
ZOOMEX_API_KEY=your_api_key
ZOOMEX_SECRET_KEY=your_secret_key
ZOOMEX_TESTNET=false
ZOOMEX_RECV_WINDOW=5000
```

## Using the Facade

### Basic usage

```php
use Tigusigalpa\Zoomex\Facades\Zoomex;
use Tigusigalpa\Zoomex\DTO\Market\GetTickersRequest;
use Tigusigalpa\Zoomex\Enums\Category;

class TradingController extends Controller
{
    public function index()
    {
        $tickers = Zoomex::market()->getTickers(
            new GetTickersRequest(category: Category::LINEAR, symbol: 'BTCUSDT')
        );
        
        return view('trading.index', compact('tickers'));
    }
}
```

### All services via Facade

```php
// Market data
$tickers = Zoomex::market()->getTickers($request);
$orderbook = Zoomex::market()->getOrderbook($request);

// Trading
$order = Zoomex::trade()->placeOrder($request);
$orders = Zoomex::trade()->getOpenOrders($request);

// Positions
$positions = Zoomex::position()->getPositionInfo($request);

// Account
$balance = Zoomex::account()->getWalletBalance($request);

// Assets
$deposits = Zoomex::asset()->getDepositRecords($request);
```

## Dependency Injection

### Controller injection

```php
use Tigusigalpa\Zoomex\Contracts\ClientInterface;

class TradingController extends Controller
{
    public function __construct(
        private ClientInterface $zoomex
    ) {}
    
    public function placeOrder(Request $request)
    {
        $order = $this->zoomex->trade()->placeOrder(
            new PlaceOrderRequest(
                category: Category::LINEAR,
                symbol: $request->symbol,
                side: OrderSide::BUY,
                orderType: OrderType::MARKET,
                qty: $request->qty
            )
        );
        
        return response()->json($order);
    }
}
```

### Service injection

```php
namespace App\Services;

use Tigusigalpa\Zoomex\Contracts\ClientInterface;

class TradingService
{
    public function __construct(
        private ClientInterface $zoomex
    ) {}
    
    public function getPortfolio(): array
    {
        $balance = $this->zoomex->account()->getWalletBalance(
            new GetWalletBalanceRequest(accountType: AccountType::CONTRACT)
        );
        
        $positions = $this->zoomex->position()->getPositionInfo(
            new GetPositionInfoRequest(category: Category::LINEAR)
        );
        
        return [
            'balance' => $balance,
            'positions' => $positions,
        ];
    }
}
```

## Service Container

The client is registered as a singleton:

```php
// Both return the same instance
$client1 = app(ClientInterface::class);
$client2 = app(ClientInterface::class);

$client1 === $client2; // true
```

## Artisan Commands

### Create trading command

```php
namespace App\Console\Commands;

use Illuminate\Console\Command;
use Tigusigalpa\Zoomex\Facades\Zoomex;

class CheckPrices extends Command
{
    protected $signature = 'zoomex:prices';
    protected $description = 'Check current prices';
    
    public function handle()
    {
        $tickers = Zoomex::market()->getTickers(
            new GetTickersRequest(category: Category::LINEAR)
        );
        
        foreach ($tickers['list'] as $ticker) {
            $this->info("{$ticker['symbol']}: {$ticker['lastPrice']}");
        }
    }
}
```

### Schedule commands

`app/Console/Kernel.php`:
```php
protected function schedule(Schedule $schedule)
{
    $schedule->command('zoomex:prices')->everyMinute();
}
```

## Jobs & Queues

### Create job

```php
namespace App\Jobs;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;
use Tigusigalpa\Zoomex\Contracts\ClientInterface;

class PlaceOrderJob implements ShouldQueue
{
    use InteractsWithQueue, Queueable;
    
    public function __construct(
        public string $symbol,
        public string $qty
    ) {}
    
    public function handle(ClientInterface $zoomex)
    {
        $order = $zoomex->trade()->placeOrder(new PlaceOrderRequest(
            category: Category::LINEAR,
            symbol: $this->symbol,
            side: OrderSide::BUY,
            orderType: OrderType::MARKET,
            qty: $this->qty
        ));
        
        \Log::info('Order placed', ['order_id' => $order['orderId']]);
    }
}
```

### Dispatch job

```php
PlaceOrderJob::dispatch('BTCUSDT', '0.001');
```

## Events & Listeners

### Create event

```php
namespace App\Events;

class OrderPlaced
{
    public function __construct(
        public array $order
    ) {}
}
```

### Create listener

```php
namespace App\Listeners;

use App\Events\OrderPlaced;
use Illuminate\Support\Facades\Log;

class LogOrderPlaced
{
    public function handle(OrderPlaced $event)
    {
        Log::info('Order placed', [
            'order_id' => $event->order['orderId'],
            'symbol' => $event->order['symbol'],
        ]);
    }
}
```

### Dispatch event

```php
$order = Zoomex::trade()->placeOrder($request);
event(new OrderPlaced($order));
```

## Middleware

### Rate limiting

```php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Support\Facades\RateLimiter;

class ZoomexRateLimit
{
    public function handle($request, Closure $next)
    {
        $executed = RateLimiter::attempt(
            'zoomex-api',
            100, // 100 requests per minute
            function() use ($next, $request) {
                return $next($request);
            }
        );
        
        if (!$executed) {
            return response()->json(['error' => 'Rate limit exceeded'], 429);
        }
        
        return $executed;
    }
}
```

## Validation

### Form request

```php
namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class PlaceOrderRequest extends FormRequest
{
    public function rules()
    {
        return [
            'symbol' => 'required|string',
            'side' => 'required|in:Buy,Sell',
            'qty' => 'required|numeric|min:0.001',
            'price' => 'nullable|numeric|min:0',
        ];
    }
}
```

### Controller

```php
public function placeOrder(PlaceOrderRequest $request)
{
    $order = Zoomex::trade()->placeOrder(
        new \Tigusigalpa\Zoomex\DTO\Trade\PlaceOrderRequest(
            category: Category::LINEAR,
            symbol: $request->symbol,
            side: OrderSide::from($request->side),
            orderType: OrderType::LIMIT,
            qty: $request->qty,
            price: $request->price
        )
    );
    
    return response()->json($order);
}
```

## Exception Handling

### Global handler

`app/Exceptions/Handler.php`:
```php
use Tigusigalpa\Zoomex\Exceptions\{ZoomexApiException, ZoomexRequestException};

public function register()
{
    $this->reportable(function (ZoomexApiException $e) {
        \Log::error('Zoomex API error', [
            'code' => $e->retCode,
            'message' => $e->retMsg,
            'extra' => $e->retExtInfo,
        ]);
    });
    
    $this->reportable(function (ZoomexRequestException $e) {
        \Log::error('Zoomex request error', [
            'message' => $e->getMessage(),
            'url' => $e->requestUrl,
            'method' => $e->requestMethod,
        ]);
    });
}
```

### Render custom response

```php
public function render($request, Throwable $exception)
{
    if ($exception instanceof ZoomexApiException) {
        return response()->json([
            'error' => $exception->retMsg,
            'code' => $exception->retCode,
        ], 400);
    }
    
    return parent::render($request, $exception);
}
```

## Testing

### Feature test

```php
namespace Tests\Feature;

use Tests\TestCase;
use Tigusigalpa\Zoomex\Facades\Zoomex;

class TradingTest extends TestCase
{
    public function test_can_get_tickers()
    {
        $response = $this->get('/api/tickers/BTCUSDT');
        
        $response->assertStatus(200)
                 ->assertJsonStructure(['list']);
    }
    
    public function test_can_place_order()
    {
        $response = $this->post('/api/orders', [
            'symbol' => 'BTCUSDT',
            'side' => 'Buy',
            'qty' => '0.001',
            'price' => '50000',
        ]);
        
        $response->assertStatus(200)
                 ->assertJsonStructure(['orderId']);
    }
}
```

### Mock client

```php
use Mockery;
use Tigusigalpa\Zoomex\Contracts\ClientInterface;

public function test_trading_service()
{
    $mock = Mockery::mock(ClientInterface::class);
    $mock->shouldReceive('trade->placeOrder')
         ->once()
         ->andReturn(['orderId' => '12345']);
    
    $this->app->instance(ClientInterface::class, $mock);
    
    $service = app(TradingService::class);
    $result = $service->placeOrder('BTCUSDT', '0.001');
    
    $this->assertEquals('12345', $result['orderId']);
}
```

## Caching

### Cache market data

```php
use Illuminate\Support\Facades\Cache;

public function getTickers(string $symbol)
{
    return Cache::remember("tickers.{$symbol}", 60, function() use ($symbol) {
        return Zoomex::market()->getTickers(
            new GetTickersRequest(category: Category::LINEAR, symbol: $symbol)
        );
    });
}
```

## Logging

### Log all API calls

```php
use Illuminate\Support\Facades\Log;

class TradingService
{
    public function placeOrder($request)
    {
        Log::info('Placing order', ['request' => $request->toArray()]);
        
        try {
            $order = $this->zoomex->trade()->placeOrder($request);
            
            Log::info('Order placed', ['order_id' => $order['orderId']]);
            
            return $order;
        } catch (ZoomexApiException $e) {
            Log::error('Order failed', [
                'error_code' => $e->retCode,
                'error_msg' => $e->retMsg,
            ]);
            
            throw $e;
        }
    }
}
```

## Next Steps

- [Configuration](Configuration) - Detailed config options
- [Code Examples](Code-Examples) - Laravel examples
- [Testing](https://laravel.com/docs/testing) - Laravel testing docs
