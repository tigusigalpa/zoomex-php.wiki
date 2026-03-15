Practical examples for common use cases.

## Simple Trading Bot

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use Tigusigalpa\Zoomex\Client;
use Tigusigalpa\Zoomex\DTO\Market\GetTickersRequest;
use Tigusigalpa\Zoomex\DTO\Trade\PlaceOrderRequest;
use Tigusigalpa\Zoomex\Enums\{Category, OrderSide, OrderType};

class SimpleBot
{
    private Client $client;
    
    public function __construct()
    {
        $this->client = Client::make()
            ->withApiKey(getenv('ZOOMEX_API_KEY'))
            ->withSecretKey(getenv('ZOOMEX_SECRET_KEY'))
            ->withTestnet(true);
    }
    
    public function run()
    {
        while (true) {
            $this->checkSignal('BTCUSDT');
            sleep(5);
        }
    }
    
    private function checkSignal(string $symbol)
    {
        $tickers = $this->client->market()->getTickers(
            new GetTickersRequest(category: Category::LINEAR, symbol: $symbol)
        );
        
        $ticker = $tickers['list'][0];
        $change = (float)$ticker['price24hPcnt'] * 100;
        
        echo "Price: {$ticker['lastPrice']}, Change: {$change}%\n";
        
        if ($change > 5) {
            $this->placeBuyOrder($symbol, $ticker['lastPrice']);
        }
    }
    
    private function placeBuyOrder(string $symbol, string $price)
    {
        try {
            $order = $this->client->trade()->placeOrder(new PlaceOrderRequest(
                category: Category::LINEAR,
                symbol: $symbol,
                side: OrderSide::BUY,
                orderType: OrderType::MARKET,
                qty: '0.001'
            ));
            
            echo "Order placed: {$order['orderId']}\n";
        } catch (\Exception $e) {
            echo "Error: {$e->getMessage()}\n";
        }
    }
}

$bot = new SimpleBot();
$bot->run();
```

## Grid Trading Bot

```php
class GridBot
{
    private Client $client;
    private array $config;
    
    public function __construct(array $config)
    {
        $this->client = Client::make()
            ->withApiKey($config['api_key'])
            ->withSecretKey($config['secret_key'])
            ->withTestnet(true);
            
        $this->config = $config;
    }
    
    public function createGrid()
    {
        $symbol = $this->config['symbol'];
        $lowerPrice = $this->config['lower_price'];
        $upperPrice = $this->config['upper_price'];
        $gridLevels = $this->config['grid_levels'];
        $qtyPerGrid = $this->config['qty_per_grid'];
        
        $priceStep = ($upperPrice - $lowerPrice) / ($gridLevels - 1);
        
        for ($i = 0; $i < $gridLevels; $i++) {
            $price = $lowerPrice + ($priceStep * $i);
            
            // Buy orders below current price
            $this->client->trade()->placeOrder(new PlaceOrderRequest(
                category: Category::LINEAR,
                symbol: $symbol,
                side: OrderSide::BUY,
                orderType: OrderType::LIMIT,
                qty: $qtyPerGrid,
                price: (string)$price,
                orderLinkId: "grid-buy-{$i}"
            ));
            
            // Sell orders above current price
            $sellPrice = $price + $priceStep;
            $this->client->trade()->placeOrder(new PlaceOrderRequest(
                category: Category::LINEAR,
                symbol: $symbol,
                side: OrderSide::SELL,
                orderType: OrderType::LIMIT,
                qty: $qtyPerGrid,
                price: (string)$sellPrice,
                orderLinkId: "grid-sell-{$i}"
            ));
        }
    }
}

$bot = new GridBot([
    'api_key' => getenv('ZOOMEX_API_KEY'),
    'secret_key' => getenv('ZOOMEX_SECRET_KEY'),
    'symbol' => 'BTCUSDT',
    'lower_price' => 45000,
    'upper_price' => 55000,
    'grid_levels' => 10,
    'qty_per_grid' => '0.001',
]);

$bot->createGrid();
```

## WebSocket Price Monitor

```php
use Tigusigalpa\Zoomex\WebSocket;

class PriceMonitor
{
    private WebSocket $ws;
    private array $alerts = [];
    
    public function __construct()
    {
        $this->ws = new WebSocket(['testnet' => true]);
    }
    
    public function addAlert(string $symbol, float $price, callable $callback)
    {
        $this->alerts[$symbol] = ['price' => $price, 'callback' => $callback];
    }
    
    public function start()
    {
        foreach (array_keys($this->alerts) as $symbol) {
            $this->ws->subscribe(["tickers.{$symbol}"], function($data) {
                $this->checkAlerts($data);
            });
        }
        
        $this->ws->run();
    }
    
    private function checkAlerts(array $data)
    {
        $symbol = $data['symbol'];
        $price = (float)$data['lastPrice'];
        
        if (isset($this->alerts[$symbol])) {
            $alert = $this->alerts[$symbol];
            
            if ($price >= $alert['price']) {
                $alert['callback']($symbol, $price);
                unset($this->alerts[$symbol]);
            }
        }
    }
}

$monitor = new PriceMonitor();

$monitor->addAlert('BTCUSDT', 60000, function($symbol, $price) {
    echo "Alert! {$symbol} reached {$price}\n";
    // Send notification, place order, etc.
});

$monitor->start();
```

## Portfolio Tracker

```php
class PortfolioTracker
{
    private Client $client;
    
    public function __construct(Client $client)
    {
        $this->client = $client;
    }
    
    public function getPortfolio(): array
    {
        $balance = $this->client->account()->getWalletBalance(
            new GetWalletBalanceRequest(accountType: AccountType::CONTRACT)
        );
        
        $positions = $this->client->position()->getPositionInfo(
            new GetPositionInfoRequest(category: Category::LINEAR)
        );
        
        return [
            'total_equity' => $balance['list'][0]['totalEquity'],
            'available_balance' => $balance['list'][0]['totalAvailableBalance'],
            'positions' => $this->formatPositions($positions['list']),
            'total_pnl' => $this->calculateTotalPnl($positions['list']),
        ];
    }
    
    private function formatPositions(array $positions): array
    {
        return array_map(function($pos) {
            return [
                'symbol' => $pos['symbol'],
                'size' => $pos['size'],
                'side' => $pos['side'],
                'entry_price' => $pos['avgPrice'],
                'mark_price' => $pos['markPrice'],
                'pnl' => $pos['unrealisedPnl'],
                'pnl_percent' => $this->calculatePnlPercent($pos),
            ];
        }, array_filter($positions, fn($p) => (float)$p['size'] > 0));
    }
    
    private function calculatePnlPercent(array $position): float
    {
        $entry = (float)$position['avgPrice'];
        $mark = (float)$position['markPrice'];
        
        return (($mark - $entry) / $entry) * 100;
    }
    
    private function calculateTotalPnl(array $positions): float
    {
        return array_reduce($positions, 
            fn($sum, $pos) => $sum + (float)$pos['unrealisedPnl'], 
            0
        );
    }
}

$tracker = new PortfolioTracker($client);
$portfolio = $tracker->getPortfolio();

print_r($portfolio);
```

## Laravel Service Example

```php
namespace App\Services;

use Tigusigalpa\Zoomex\Contracts\ClientInterface;
use Tigusigalpa\Zoomex\DTO\Trade\PlaceOrderRequest;
use Tigusigalpa\Zoomex\Enums\{Category, OrderSide, OrderType, TimeInForce};

class TradingService
{
    public function __construct(
        private ClientInterface $zoomex
    ) {}
    
    public function buyMarket(string $symbol, string $qty): array
    {
        return $this->zoomex->trade()->placeOrder(new PlaceOrderRequest(
            category: Category::LINEAR,
            symbol: $symbol,
            side: OrderSide::BUY,
            orderType: OrderType::MARKET,
            qty: $qty
        ));
    }
    
    public function buyLimit(string $symbol, string $qty, string $price): array
    {
        return $this->zoomex->trade()->placeOrder(new PlaceOrderRequest(
            category: Category::LINEAR,
            symbol: $symbol,
            side: OrderSide::BUY,
            orderType: OrderType::LIMIT,
            qty: $qty,
            price: $price,
            timeInForce: TimeInForce::GTC
        ));
    }
    
    public function closePosition(string $symbol): void
    {
        $positions = $this->zoomex->position()->getPositionInfo(
            new GetPositionInfoRequest(category: Category::LINEAR, symbol: $symbol)
        );
        
        if (empty($positions['list'])) {
            return;
        }
        
        $position = $positions['list'][0];
        $size = (float)$position['size'];
        
        if ($size == 0) {
            return;
        }
        
        $side = $position['side'] === 'Buy' ? OrderSide::SELL : OrderSide::BUY;
        
        $this->zoomex->trade()->placeOrder(new PlaceOrderRequest(
            category: Category::LINEAR,
            symbol: $symbol,
            side: $side,
            orderType: OrderType::MARKET,
            qty: (string)abs($size)
        ));
    }
}
```

## Next Steps

- [Trading API](Trading-API) - Trading endpoints
- [WebSocket Usage](WebSocket-Usage) - Real-time data
- [Position Management](Position-Management) - Position control
