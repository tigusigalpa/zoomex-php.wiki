Complete reference for all market data endpoints.

## Table of Contents

- [Server Time](#server-time)
- [Kline Data](#kline-data)
- [Instruments Info](#instruments-info)
- [Orderbook](#orderbook)
- [Tickers](#tickers)
- [Funding Rate History](#funding-rate-history)
- [Public Trading History](#public-trading-history)
- [Risk Limit](#risk-limit)

## Server Time

Get the current server time.

### Endpoint

`GET /cloud/trade/v3/market/time`

### Usage

```php
$serverTime = $client->market()->getServerTime();

echo "Server time (seconds): {$serverTime['timeSecond']}\n";
echo "Server time (nanoseconds): {$serverTime['timeNano']}\n";
```

### Response

```php
[
    'timeSecond' => '1234567890',
    'timeNano' => '1234567890123456789'
]
```

### Use Cases

- Synchronize local time with server
- Validate timestamp accuracy
- Debug timestamp-related issues

## Kline Data

Get candlestick/kline data for technical analysis.

### Endpoint

`GET /cloud/trade/v3/market/kline`

### Usage

```php
use Tigusigalpa\Zoomex\DTO\Market\GetKlineRequest;
use Tigusigalpa\Zoomex\Enums\Category;
use Tigusigalpa\Zoomex\Enums\Interval;

$request = new GetKlineRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    interval: Interval::ONE_HOUR,
    start: strtotime('-1 day') * 1000,  // 1 day ago (milliseconds)
    end: time() * 1000,                  // Now (milliseconds)
    limit: 200
);

$klines = $client->market()->getKline($request);

foreach ($klines['list'] as $kline) {
    [$timestamp, $open, $high, $low, $close, $volume, $turnover] = $kline;
    
    echo "Time: " . date('Y-m-d H:i:s', $timestamp / 1000) . "\n";
    echo "OHLC: {$open}, {$high}, {$low}, {$close}\n";
    echo "Volume: {$volume}\n";
}
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| category | Category | Yes | Product type (LINEAR, INVERSE, SPOT) |
| symbol | string | Yes | Symbol name (e.g., BTCUSDT) |
| interval | Interval | Yes | Kline interval |
| start | int | No | Start timestamp (ms) |
| end | int | No | End timestamp (ms) |
| limit | int | No | Limit for data size (max 200, default 200) |

### Available Intervals

- `Interval::ONE_MINUTE` - 1 minute
- `Interval::THREE_MINUTES` - 3 minutes
- `Interval::FIVE_MINUTES` - 5 minutes
- `Interval::FIFTEEN_MINUTES` - 15 minutes
- `Interval::THIRTY_MINUTES` - 30 minutes
- `Interval::ONE_HOUR` - 1 hour
- `Interval::TWO_HOURS` - 2 hours
- `Interval::FOUR_HOURS` - 4 hours
- `Interval::SIX_HOURS` - 6 hours
- `Interval::TWELVE_HOURS` - 12 hours
- `Interval::ONE_DAY` - 1 day
- `Interval::ONE_WEEK` - 1 week
- `Interval::ONE_MONTH` - 1 month

### Mark Price Kline

Get mark price kline data:

```php
$klines = $client->market()->getMarkPriceKline($request);
```

### Index Price Kline

Get index price kline data:

```php
$klines = $client->market()->getIndexPriceKline($request);
```

### Premium Index Price Kline

Get premium index price kline data:

```php
$klines = $client->market()->getPremiumIndexPriceKline($request);
```

## Instruments Info

Get instrument specifications and trading rules.

### Endpoint

`GET /cloud/trade/v3/market/instruments-info`

### Usage

```php
use Tigusigalpa\Zoomex\DTO\Market\GetInstrumentsInfoRequest;
use Tigusigalpa\Zoomex\Enums\Category;

// Get all instruments
$request = new GetInstrumentsInfoRequest(
    category: Category::LINEAR
);

$instruments = $client->market()->getInstrumentsInfo($request);

foreach ($instruments['list'] as $instrument) {
    echo "Symbol: {$instrument['symbol']}\n";
    echo "Status: {$instrument['status']}\n";
    echo "Base Coin: {$instrument['baseCoin']}\n";
    echo "Quote Coin: {$instrument['quoteCoin']}\n";
    echo "Min Order Qty: {$instrument['lotSizeFilter']['minOrderQty']}\n";
    echo "Max Order Qty: {$instrument['lotSizeFilter']['maxOrderQty']}\n";
    echo "Tick Size: {$instrument['priceFilter']['tickSize']}\n";
    echo "---\n";
}
```

### Get Specific Instrument

```php
$request = new GetInstrumentsInfoRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT'
);

$instruments = $client->market()->getInstrumentsInfo($request);
$btc = $instruments['list'][0];
```

### Pagination

```php
$cursor = null;
$allInstruments = [];

do {
    $request = new GetInstrumentsInfoRequest(
        category: Category::LINEAR,
        limit: 100,
        cursor: $cursor
    );
    
    $response = $client->market()->getInstrumentsInfo($request);
    $allInstruments = array_merge($allInstruments, $response['list']);
    
    $cursor = $response['nextPageCursor'] ?? null;
} while ($cursor);
```

## Orderbook

Get current orderbook (bids and asks).

### Endpoint

`GET /cloud/trade/v3/market/orderbook`

### Usage

```php
use Tigusigalpa\Zoomex\DTO\Market\GetOrderbookRequest;
use Tigusigalpa\Zoomex\Enums\Category;

$request = new GetOrderbookRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    limit: 50
);

$orderbook = $client->market()->getOrderbook($request);

echo "Symbol: {$orderbook['s']}\n";
echo "Update ID: {$orderbook['u']}\n";
echo "Timestamp: {$orderbook['ts']}\n";

// Best bid (highest buy price)
[$bidPrice, $bidQty] = $orderbook['b'][0];
echo "Best Bid: {$bidPrice} @ {$bidQty}\n";

// Best ask (lowest sell price)
[$askPrice, $askQty] = $orderbook['a'][0];
echo "Best Ask: {$askPrice} @ {$askQty}\n";

// Spread
$spread = $askPrice - $bidPrice;
echo "Spread: {$spread}\n";
```

### Calculate Mid Price

```php
$bestBid = (float)$orderbook['b'][0][0];
$bestAsk = (float)$orderbook['a'][0][0];
$midPrice = ($bestBid + $bestAsk) / 2;

echo "Mid Price: {$midPrice}\n";
```

### Depth Limits

- Default: 25
- Max: 200

## Tickers

Get 24-hour ticker statistics.

### Endpoint

`GET /cloud/trade/v3/market/tickers`

### Usage

```php
use Tigusigalpa\Zoomex\DTO\Market\GetTickersRequest;
use Tigusigalpa\Zoomex\Enums\Category;

// Get specific ticker
$request = new GetTickersRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT'
);

$tickers = $client->market()->getTickers($request);
$ticker = $tickers['list'][0];

echo "Symbol: {$ticker['symbol']}\n";
echo "Last Price: {$ticker['lastPrice']}\n";
echo "24h Change: {$ticker['price24hPcnt']}%\n";
echo "24h High: {$ticker['highPrice24h']}\n";
echo "24h Low: {$ticker['lowPrice24h']}\n";
echo "24h Volume: {$ticker['volume24h']}\n";
echo "24h Turnover: {$ticker['turnover24h']}\n";
echo "Open Interest: {$ticker['openInterest']}\n";
echo "Funding Rate: {$ticker['fundingRate']}\n";
```

### Get All Tickers

```php
$request = new GetTickersRequest(
    category: Category::LINEAR
);

$tickers = $client->market()->getTickers($request);

foreach ($tickers['list'] as $ticker) {
    $change = (float)$ticker['price24hPcnt'] * 100;
    echo "{$ticker['symbol']}: {$ticker['lastPrice']} ({$change}%)\n";
}
```

### Sort by Volume

```php
$tickers = $client->market()->getTickers(
    new GetTickersRequest(category: Category::LINEAR)
);

usort($tickers['list'], function($a, $b) {
    return (float)$b['volume24h'] <=> (float)$a['volume24h'];
});

echo "Top 10 by Volume:\n";
foreach (array_slice($tickers['list'], 0, 10) as $ticker) {
    echo "{$ticker['symbol']}: {$ticker['volume24h']}\n";
}
```

## Funding Rate History

Get historical funding rates for perpetual contracts.

### Endpoint

`GET /cloud/trade/v3/market/funding/history`

### Usage

```php
use Tigusigalpa\Zoomex\DTO\Market\GetFundingRateHistoryRequest;
use Tigusigalpa\Zoomex\Enums\Category;

$request = new GetFundingRateHistoryRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    startTime: strtotime('-7 days') * 1000,
    endTime: time() * 1000,
    limit: 200
);

$history = $client->market()->getFundingRateHistory($request);

foreach ($history['list'] as $entry) {
    $timestamp = (int)$entry['fundingRateTimestamp'];
    $rate = (float)$entry['fundingRate'] * 100;
    
    echo date('Y-m-d H:i:s', $timestamp / 1000);
    echo " - Rate: {$rate}%\n";
}
```

### Calculate Average Funding Rate

```php
$rates = array_map(
    fn($entry) => (float)$entry['fundingRate'],
    $history['list']
);

$avgRate = array_sum($rates) / count($rates);
echo "Average Funding Rate: " . ($avgRate * 100) . "%\n";
```

## Public Trading History

Get recent public trades.

### Endpoint

`GET /cloud/trade/v3/market/recent-trade`

### Usage

```php
use Tigusigalpa\Zoomex\DTO\Market\GetPublicTradingHistoryRequest;
use Tigusigalpa\Zoomex\Enums\Category;

$request = new GetPublicTradingHistoryRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    limit: 100
);

$trades = $client->market()->getPublicTradingHistory($request);

foreach ($trades['list'] as $trade) {
    echo "Time: {$trade['time']}\n";
    echo "Price: {$trade['price']}\n";
    echo "Size: {$trade['size']}\n";
    echo "Side: {$trade['side']}\n";
    echo "---\n";
}
```

### Calculate Trade Statistics

```php
$buyVolume = 0;
$sellVolume = 0;

foreach ($trades['list'] as $trade) {
    $volume = (float)$trade['size'];
    
    if ($trade['side'] === 'Buy') {
        $buyVolume += $volume;
    } else {
        $sellVolume += $volume;
    }
}

$totalVolume = $buyVolume + $sellVolume;
$buyRatio = ($buyVolume / $totalVolume) * 100;

echo "Buy Volume: {$buyVolume}\n";
echo "Sell Volume: {$sellVolume}\n";
echo "Buy Ratio: {$buyRatio}%\n";
```

## Risk Limit

Get risk limit information.

### Endpoint

`GET /cloud/trade/v3/market/risk-limit/info`

### Usage

```php
use Tigusigalpa\Zoomex\DTO\Market\GetRiskLimitRequest;
use Tigusigalpa\Zoomex\Enums\Category;

$request = new GetRiskLimitRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT'
);

$riskLimits = $client->market()->getRiskLimit($request);

foreach ($riskLimits['list'] as $limit) {
    echo "ID: {$limit['id']}\n";
    echo "Risk Limit: {$limit['riskLimitValue']}\n";
    echo "Maintenance Margin: {$limit['maintenanceMargin']}\n";
    echo "Initial Margin: {$limit['initialMargin']}\n";
    echo "Max Leverage: {$limit['maxLeverage']}\n";
    echo "---\n";
}
```

## Complete Example

Here's a complete market data dashboard:

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use Tigusigalpa\Zoomex\Client;
use Tigusigalpa\Zoomex\DTO\Market\GetTickersRequest;
use Tigusigalpa\Zoomex\DTO\Market\GetOrderbookRequest;
use Tigusigalpa\Zoomex\DTO\Market\GetKlineRequest;
use Tigusigalpa\Zoomex\Enums\Category;
use Tigusigalpa\Zoomex\Enums\Interval;

class MarketDashboard
{
    private Client $client;
    
    public function __construct()
    {
        $this->client = new Client();
    }
    
    public function displayMarketData(string $symbol): void
    {
        echo "=== Market Data for {$symbol} ===\n\n";
        
        // Ticker
        $this->displayTicker($symbol);
        
        // Orderbook
        $this->displayOrderbook($symbol);
        
        // Recent Klines
        $this->displayKlines($symbol);
    }
    
    private function displayTicker(string $symbol): void
    {
        $request = new GetTickersRequest(
            category: Category::LINEAR,
            symbol: $symbol
        );
        
        $tickers = $this->client->market()->getTickers($request);
        $ticker = $tickers['list'][0];
        
        echo "--- Ticker ---\n";
        echo "Last Price: {$ticker['lastPrice']}\n";
        echo "24h Change: {$ticker['price24hPcnt']}%\n";
        echo "24h High: {$ticker['highPrice24h']}\n";
        echo "24h Low: {$ticker['lowPrice24h']}\n";
        echo "24h Volume: {$ticker['volume24h']}\n";
        echo "Funding Rate: {$ticker['fundingRate']}\n";
        echo "\n";
    }
    
    private function displayOrderbook(string $symbol): void
    {
        $request = new GetOrderbookRequest(
            category: Category::LINEAR,
            symbol: $symbol,
            limit: 10
        );
        
        $orderbook = $this->client->market()->getOrderbook($request);
        
        echo "--- Orderbook ---\n";
        echo "Top 5 Asks:\n";
        foreach (array_slice($orderbook['a'], 0, 5) as $ask) {
            echo "  {$ask[0]} @ {$ask[1]}\n";
        }
        
        echo "Top 5 Bids:\n";
        foreach (array_slice($orderbook['b'], 0, 5) as $bid) {
            echo "  {$bid[0]} @ {$bid[1]}\n";
        }
        echo "\n";
    }
    
    private function displayKlines(string $symbol): void
    {
        $request = new GetKlineRequest(
            category: Category::LINEAR,
            symbol: $symbol,
            interval: Interval::ONE_HOUR,
            limit: 5
        );
        
        $klines = $this->client->market()->getKline($request);
        
        echo "--- Recent 1H Klines ---\n";
        foreach ($klines['list'] as $kline) {
            [$time, $open, $high, $low, $close, $volume] = $kline;
            $timestamp = date('Y-m-d H:i', $time / 1000);
            echo "{$timestamp}: O:{$open} H:{$high} L:{$low} C:{$close} V:{$volume}\n";
        }
        echo "\n";
    }
}

$dashboard = new MarketDashboard();
$dashboard->displayMarketData('BTCUSDT');
```

## Next Steps

- **[Trading API](Trading-API)** - Place and manage orders
- **[WebSocket Usage](WebSocket-Usage)** - Real-time market data
- **[Code Examples](Code-Examples)** - More examples

## See Also

- [REST API Usage](REST-API-Usage) - General REST API guide
- [DTOs Reference](DTOs-Reference) - All request DTOs
- [Enums Reference](Enums-Reference) - Available enums
