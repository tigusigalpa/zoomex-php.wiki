Custom configurations, extensions, and advanced usage patterns.

## Custom HTTP Client

### Override Guzzle options

```php
use GuzzleHttp\Client as GuzzleClient;
use Tigusigalpa\Zoomex\Client;

$httpClient = new GuzzleClient([
    'timeout' => 60,
    'connect_timeout' => 15,
    'verify' => true,
    'http_errors' => false,
    'headers' => [
        'User-Agent' => 'MyTradingBot/1.0',
    ],
]);

// Note: Current implementation doesn't expose this,
// but you can extend the Client class
```

### Custom retry logic

```php
class RetryableClient extends Client
{
    protected function doRequest(string $method, string $endpoint, array $params, bool $authenticated): array
    {
        $maxRetries = 3;
        $attempt = 0;
        
        while ($attempt < $maxRetries) {
            try {
                return parent::doRequest($method, $endpoint, $params, $authenticated);
            } catch (ZoomexRequestException $e) {
                $attempt++;
                if ($attempt >= $maxRetries) throw $e;
                
                // Exponential backoff
                sleep(pow(2, $attempt));
            }
        }
    }
}
```

## Custom Service Classes

### Extend existing services

```php
namespace App\Services\Zoomex;

use Tigusigalpa\Zoomex\Services\TradeService as BaseTradeService;

class TradeService extends BaseTradeService
{
    public function placeBuyMarket(string $symbol, string $qty): array
    {
        return $this->placeOrder(new PlaceOrderRequest(
            category: Category::LINEAR,
            symbol: $symbol,
            side: OrderSide::BUY,
            orderType: OrderType::MARKET,
            qty: $qty
        ));
    }
    
    public function placeSellMarket(string $symbol, string $qty): array
    {
        return $this->placeOrder(new PlaceOrderRequest(
            category: Category::LINEAR,
            symbol: $symbol,
            side: OrderSide::SELL,
            orderType: OrderType::MARKET,
            qty: $qty
        ));
    }
    
    public function closePosition(string $symbol): void
    {
        $positions = $this->client->position()->getPositionInfo(
            new GetPositionInfoRequest(category: Category::LINEAR, symbol: $symbol)
        );
        
        if (empty($positions['list'])) return;
        
        $position = $positions['list'][0];
        $size = abs((float)$position['size']);
        
        if ($size == 0) return;
        
        $side = $position['side'] === 'Buy' ? OrderSide::SELL : OrderSide::BUY;
        
        $this->placeOrder(new PlaceOrderRequest(
            category: Category::LINEAR,
            symbol: $symbol,
            side: $side,
            orderType: OrderType::MARKET,
            qty: (string)$size
        ));
    }
}
```

### Create custom service

```php
namespace App\Services\Zoomex;

use Tigusigalpa\Zoomex\Client;

class AnalyticsService
{
    public function __construct(
        private Client $client
    ) {}
    
    public function getMarketSummary(string $symbol): array
    {
        $tickers = $this->client->market()->getTickers(
            new GetTickersRequest(category: Category::LINEAR, symbol: $symbol)
        );
        
        $orderbook = $this->client->market()->getOrderbook(
            new GetOrderbookRequest(category: Category::LINEAR, symbol: $symbol, limit: 50)
        );
        
        $ticker = $tickers['list'][0];
        
        return [
            'symbol' => $symbol,
            'price' => $ticker['lastPrice'],
            'change_24h' => (float)$ticker['price24hPcnt'] * 100,
            'volume_24h' => $ticker['volume24h'],
            'bid' => $orderbook['b'][0][0],
            'ask' => $orderbook['a'][0][0],
            'spread' => (float)$orderbook['a'][0][0] - (float)$orderbook['b'][0][0],
            'bid_depth' => array_sum(array_column($orderbook['b'], 1)),
            'ask_depth' => array_sum(array_column($orderbook['a'], 1)),
        ];
    }
}
```

## Request/Response Middleware

### Log all requests

```php
class LoggingClient extends Client
{
    protected function doRequest(string $method, string $endpoint, array $params, bool $authenticated): array
    {
        $startTime = microtime(true);
        
        \Log::info('Zoomex API Request', [
            'method' => $method,
            'endpoint' => $endpoint,
            'params' => $params,
            'authenticated' => $authenticated,
        ]);
        
        try {
            $response = parent::doRequest($method, $endpoint, $params, $authenticated);
            
            $duration = microtime(true) - $startTime;
            
            \Log::info('Zoomex API Response', [
                'endpoint' => $endpoint,
                'duration' => $duration,
                'success' => true,
            ]);
            
            return $response;
        } catch (\Exception $e) {
            $duration = microtime(true) - $startTime;
            
            \Log::error('Zoomex API Error', [
                'endpoint' => $endpoint,
                'duration' => $duration,
                'error' => $e->getMessage(),
            ]);
            
            throw $e;
        }
    }
}
```

### Rate limiting

```php
class RateLimitedClient extends Client
{
    private array $requestTimes = [];
    private int $maxRequestsPerMinute = 100;
    
    protected function doRequest(string $method, string $endpoint, array $params, bool $authenticated): array
    {
        $this->enforceRateLimit();
        
        $this->requestTimes[] = time();
        
        return parent::doRequest($method, $endpoint, $params, $authenticated);
    }
    
    private function enforceRateLimit(): void
    {
        $now = time();
        $oneMinuteAgo = $now - 60;
        
        // Remove old requests
        $this->requestTimes = array_filter(
            $this->requestTimes,
            fn($time) => $time > $oneMinuteAgo
        );
        
        if (count($this->requestTimes) >= $this->maxRequestsPerMinute) {
            $oldestRequest = min($this->requestTimes);
            $waitTime = 60 - ($now - $oldestRequest);
            
            if ($waitTime > 0) {
                sleep($waitTime);
            }
        }
    }
}
```

### Response caching

```php
class CachedClient extends Client
{
    private array $cache = [];
    private int $cacheTtl = 5; // seconds
    
    protected function doRequest(string $method, string $endpoint, array $params, bool $authenticated): array
    {
        // Only cache GET requests
        if ($method !== 'GET') {
            return parent::doRequest($method, $endpoint, $params, $authenticated);
        }
        
        $cacheKey = md5($endpoint . json_encode($params));
        
        if (isset($this->cache[$cacheKey])) {
            $cached = $this->cache[$cacheKey];
            
            if (time() - $cached['time'] < $this->cacheTtl) {
                return $cached['data'];
            }
        }
        
        $response = parent::doRequest($method, $endpoint, $params, $authenticated);
        
        $this->cache[$cacheKey] = [
            'data' => $response,
            'time' => time(),
        ];
        
        return $response;
    }
}
```

## Custom DTOs

### Create custom DTO

```php
namespace App\DTO;

class QuickBuyRequest
{
    public function __construct(
        public readonly string $symbol,
        public readonly string $qty,
        public readonly ?string $maxPrice = null
    ) {}
    
    public function toPlaceOrderRequest(): PlaceOrderRequest
    {
        return new PlaceOrderRequest(
            category: Category::LINEAR,
            symbol: $this->symbol,
            side: OrderSide::BUY,
            orderType: $this->maxPrice ? OrderType::LIMIT : OrderType::MARKET,
            qty: $this->qty,
            price: $this->maxPrice,
            timeInForce: $this->maxPrice ? TimeInForce::IOC : null
        );
    }
}
```

### DTO builder pattern

```php
class OrderBuilder
{
    private Category $category = Category::LINEAR;
    private ?string $symbol = null;
    private ?OrderSide $side = null;
    private OrderType $orderType = OrderType::MARKET;
    private ?string $qty = null;
    private ?string $price = null;
    private ?TimeInForce $timeInForce = null;
    private ?string $takeProfit = null;
    private ?string $stopLoss = null;
    
    public function symbol(string $symbol): self
    {
        $this->symbol = $symbol;
        return $this;
    }
    
    public function buy(string $qty): self
    {
        $this->side = OrderSide::BUY;
        $this->qty = $qty;
        return $this;
    }
    
    public function sell(string $qty): self
    {
        $this->side = OrderSide::SELL;
        $this->qty = $qty;
        return $this;
    }
    
    public function limit(string $price): self
    {
        $this->orderType = OrderType::LIMIT;
        $this->price = $price;
        $this->timeInForce = TimeInForce::GTC;
        return $this;
    }
    
    public function market(): self
    {
        $this->orderType = OrderType::MARKET;
        return $this;
    }
    
    public function withTakeProfit(string $price): self
    {
        $this->takeProfit = $price;
        return $this;
    }
    
    public function withStopLoss(string $price): self
    {
        $this->stopLoss = $price;
        return $this;
    }
    
    public function build(): PlaceOrderRequest
    {
        return new PlaceOrderRequest(
            category: $this->category,
            symbol: $this->symbol,
            side: $this->side,
            orderType: $this->orderType,
            qty: $this->qty,
            price: $this->price,
            timeInForce: $this->timeInForce,
            takeProfit: $this->takeProfit,
            stopLoss: $this->stopLoss
        );
    }
}

// Usage
$order = (new OrderBuilder())
    ->symbol('BTCUSDT')
    ->buy('0.01')
    ->limit('50000')
    ->withTakeProfit('55000')
    ->withStopLoss('48000')
    ->build();
```

## WebSocket Extensions

### Custom WebSocket handler

```php
class TradingWebSocket extends WebSocket
{
    private array $handlers = [];
    
    public function onOrderUpdate(callable $handler): self
    {
        $this->handlers['order'] = $handler;
        $this->subscribePrivateOrders($handler);
        return $this;
    }
    
    public function onPositionUpdate(callable $handler): self
    {
        $this->handlers['position'] = $handler;
        $this->subscribePrivatePositions($handler);
        return $this;
    }
    
    public function onPriceAlert(string $symbol, float $price, callable $handler): self
    {
        $this->subscribe(["tickers.{$symbol}"], function($data) use ($price, $handler) {
            $currentPrice = (float)$data['lastPrice'];
            
            if ($currentPrice >= $price) {
                $handler($symbol, $currentPrice);
            }
        });
        
        return $this;
    }
}

// Usage
$ws = new TradingWebSocket(['testnet' => true]);

$ws->onOrderUpdate(function($data) {
    echo "Order update\n";
})->onPositionUpdate(function($data) {
    echo "Position update\n";
})->onPriceAlert('BTCUSDT', 60000, function($symbol, $price) {
    echo "Alert! {$symbol} reached {$price}\n";
})->run();
```

### Reconnection wrapper

```php
class ReconnectingWebSocket
{
    private WebSocket $ws;
    private array $subscriptions = [];
    
    public function __construct(array $config)
    {
        $this->config = $config;
        $this->connect();
    }
    
    private function connect(): void
    {
        $this->ws = new WebSocket($this->config);
        
        // Resubscribe to all topics
        foreach ($this->subscriptions as $topic => $handler) {
            $this->ws->subscribe([$topic], $handler);
        }
    }
    
    public function subscribe(array $topics, callable $handler): void
    {
        foreach ($topics as $topic) {
            $this->subscriptions[$topic] = $handler;
        }
        
        $this->ws->subscribe($topics, $handler);
    }
    
    public function run(): void
    {
        while (true) {
            try {
                $this->ws->run();
            } catch (\Exception $e) {
                \Log::error('WebSocket error: ' . $e->getMessage());
                sleep(5);
                $this->connect();
            }
        }
    }
}
```

## Laravel Service Provider Extensions

### Custom service provider

```php
namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Tigusigalpa\Zoomex\Client;
use App\Services\Zoomex\AnalyticsService;

class ZoomexServiceProvider extends ServiceProvider
{
    public function register()
    {
        // Register custom analytics service
        $this->app->singleton(AnalyticsService::class, function ($app) {
            return new AnalyticsService($app->make(Client::class));
        });
        
        // Register multiple clients
        $this->app->singleton('zoomex.testnet', function ($app) {
            return Client::make()
                ->withTestnet(true)
                ->withApiKey(config('zoomex.testnet_api_key'))
                ->withSecretKey(config('zoomex.testnet_secret_key'));
        });
        
        $this->app->singleton('zoomex.production', function ($app) {
            return Client::make()
                ->withTestnet(false)
                ->withApiKey(config('zoomex.api_key'))
                ->withSecretKey(config('zoomex.secret_key'));
        });
    }
}
```

## Performance Optimization

### Batch requests

```php
class BatchProcessor
{
    private Client $client;
    private array $queue = [];
    
    public function queueTicker(string $symbol): void
    {
        $this->queue[] = ['type' => 'ticker', 'symbol' => $symbol];
    }
    
    public function process(): array
    {
        $results = [];
        
        // Group by type
        $grouped = [];
        foreach ($this->queue as $item) {
            $grouped[$item['type']][] = $item;
        }
        
        // Process tickers
        if (isset($grouped['ticker'])) {
            foreach ($grouped['ticker'] as $item) {
                $results[] = $this->client->market()->getTickers(
                    new GetTickersRequest(
                        category: Category::LINEAR,
                        symbol: $item['symbol']
                    )
                );
                
                usleep(50000); // 50ms delay between requests
            }
        }
        
        $this->queue = [];
        
        return $results;
    }
}
```

### Connection pooling

```php
class ClientPool
{
    private array $clients = [];
    private int $poolSize = 5;
    private int $currentIndex = 0;
    
    public function __construct(array $config)
    {
        for ($i = 0; $i < $this->poolSize; $i++) {
            $this->clients[] = new Client($config);
        }
    }
    
    public function getClient(): Client
    {
        $client = $this->clients[$this->currentIndex];
        $this->currentIndex = ($this->currentIndex + 1) % $this->poolSize;
        return $client;
    }
}
```

## Error Recovery

### Circuit breaker pattern

```php
class CircuitBreaker
{
    private int $failureCount = 0;
    private int $threshold = 5;
    private int $timeout = 60;
    private ?int $openedAt = null;
    
    public function call(callable $callback)
    {
        if ($this->isOpen()) {
            throw new \Exception('Circuit breaker is open');
        }
        
        try {
            $result = $callback();
            $this->onSuccess();
            return $result;
        } catch (\Exception $e) {
            $this->onFailure();
            throw $e;
        }
    }
    
    private function isOpen(): bool
    {
        if ($this->openedAt === null) {
            return false;
        }
        
        if (time() - $this->openedAt > $this->timeout) {
            $this->reset();
            return false;
        }
        
        return true;
    }
    
    private function onSuccess(): void
    {
        $this->failureCount = 0;
    }
    
    private function onFailure(): void
    {
        $this->failureCount++;
        
        if ($this->failureCount >= $this->threshold) {
            $this->openedAt = time();
        }
    }
    
    private function reset(): void
    {
        $this->failureCount = 0;
        $this->openedAt = null;
    }
}
```

## Testing Helpers

### Mock client

```php
class MockClient extends Client
{
    private array $responses = [];
    
    public function mockResponse(string $endpoint, array $response): void
    {
        $this->responses[$endpoint] = $response;
    }
    
    protected function doRequest(string $method, string $endpoint, array $params, bool $authenticated): array
    {
        if (isset($this->responses[$endpoint])) {
            return $this->responses[$endpoint];
        }
        
        return parent::doRequest($method, $endpoint, $params, $authenticated);
    }
}

// Usage in tests
$client = new MockClient();
$client->mockResponse('/cloud/trade/v3/market/tickers', [
    'list' => [['symbol' => 'BTCUSDT', 'lastPrice' => '50000']]
]);
```

## Next Steps

- [Code Examples](Code-Examples) - Practical examples
- [Laravel Integration](Laravel-Integration) - Laravel-specific features
- [Error Handling](Error-Handling) - Error handling patterns
