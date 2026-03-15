Complete guide to using WebSocket for real-time data streaming.

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Public Channels](#public-channels)
- [Private Channels](#private-channels)
- [Event Loop](#event-loop)
- [Best Practices](#best-practices)

## Introduction

WebSocket provides real-time streaming data for:

- **Public Data**: Orderbook, trades, tickers, klines
- **Private Data**: Orders, positions, executions, wallet updates

### When to Use WebSocket

Use WebSocket when you need:
- Real-time price updates
- Live orderbook changes
- Instant order notifications
- Position updates
- High-frequency data

Use REST API when you need:
- One-time data fetches
- Historical data
- Placing orders
- Account management

## Getting Started

### Basic Setup

```php
use Tigusigalpa\Zoomex\WebSocket;

$ws = new WebSocket([
    'api_key' => 'your_api_key',
    'secret_key' => 'your_secret_key',
    'testnet' => false,
]);
```

### Simple Example

```php
use Tigusigalpa\Zoomex\WebSocket;

$ws = new WebSocket(['testnet' => true]);

// Subscribe to orderbook
$ws->subscribeOrderbook('BTCUSDT', 50, function ($data) {
    echo "Best bid: {$data['b'][0][0]}\n";
    echo "Best ask: {$data['a'][0][0]}\n";
});

// Run the event loop
$ws->run();
```

## Public Channels

Public channels don't require authentication.

### Orderbook

Subscribe to orderbook updates:

```php
$ws->subscribeOrderbook('BTCUSDT', 50, function ($data) {
    echo "Symbol: {$data['s']}\n";
    echo "Update ID: {$data['u']}\n";
    
    // Bids (buy orders)
    echo "Top 5 Bids:\n";
    foreach (array_slice($data['b'], 0, 5) as $bid) {
        echo "  Price: {$bid[0]}, Qty: {$bid[1]}\n";
    }
    
    // Asks (sell orders)
    echo "Top 5 Asks:\n";
    foreach (array_slice($data['a'], 0, 5) as $ask) {
        echo "  Price: {$ask[0]}, Qty: {$ask[1]}\n";
    }
});
```

**Depth Options**: 1, 50, 200, 1000

```php
// Level 1 (best bid/ask only)
$ws->subscribeOrderbook('BTCUSDT', 1, $handler);

// Level 50 (top 50 levels)
$ws->subscribeOrderbook('BTCUSDT', 50, $handler);

// Level 200 (top 200 levels)
$ws->subscribeOrderbook('BTCUSDT', 200, $handler);
```

### Public Trades

Subscribe to public trades:

```php
$ws->subscribe(['publicTrade.BTCUSDT'], function ($data) {
    foreach ($data as $trade) {
        echo "Trade ID: {$trade['execId']}\n";
        echo "Price: {$trade['price']}\n";
        echo "Quantity: {$trade['size']}\n";
        echo "Side: {$trade['side']}\n";
        echo "Time: {$trade['time']}\n";
    }
});
```

### Tickers

Subscribe to ticker updates:

```php
$ws->subscribe(['tickers.BTCUSDT'], function ($data) {
    $ticker = $data;
    
    echo "Symbol: {$ticker['symbol']}\n";
    echo "Last Price: {$ticker['lastPrice']}\n";
    echo "24h Change: {$ticker['price24hPcnt']}%\n";
    echo "24h Volume: {$ticker['volume24h']}\n";
    echo "24h High: {$ticker['highPrice24h']}\n";
    echo "24h Low: {$ticker['lowPrice24h']}\n";
});
```

### Klines (Candlesticks)

Subscribe to kline updates:

```php
// 1-minute klines
$ws->subscribe(['kline.1.BTCUSDT'], function ($data) {
    foreach ($data as $kline) {
        echo "Open: {$kline['open']}\n";
        echo "High: {$kline['high']}\n";
        echo "Low: {$kline['low']}\n";
        echo "Close: {$kline['close']}\n";
        echo "Volume: {$kline['volume']}\n";
    }
});

// Available intervals: 1, 3, 5, 15, 30, 60, 120, 240, 360, 720, D, W, M
$ws->subscribe(['kline.60.BTCUSDT'], $handler);  // 1 hour
$ws->subscribe(['kline.D.BTCUSDT'], $handler);   // 1 day
```

### Liquidations

Subscribe to liquidation events:

```php
$ws->subscribe(['liquidation.BTCUSDT'], function ($data) {
    echo "Liquidation occurred!\n";
    echo "Price: {$data['price']}\n";
    echo "Size: {$data['size']}\n";
    echo "Side: {$data['side']}\n";
});
```

### Multiple Subscriptions

Subscribe to multiple topics at once:

```php
$topics = [
    'orderbook.50.BTCUSDT',
    'publicTrade.BTCUSDT',
    'tickers.BTCUSDT',
];

$ws->subscribe($topics, function ($data) {
    // Handle all updates
    print_r($data);
});
```

## Private Channels

Private channels require authentication.

### Order Updates

Get real-time order updates:

```php
$ws = new WebSocket([
    'api_key' => 'your_api_key',
    'secret_key' => 'your_secret_key',
]);

$ws->subscribePrivateOrders(function ($data) {
    foreach ($data as $order) {
        echo "Order ID: {$order['orderId']}\n";
        echo "Symbol: {$order['symbol']}\n";
        echo "Side: {$order['side']}\n";
        echo "Status: {$order['orderStatus']}\n";
        echo "Price: {$order['price']}\n";
        echo "Quantity: {$order['qty']}\n";
        echo "Filled: {$order['cumExecQty']}\n";
        echo "---\n";
    }
});

$ws->run();
```

### Position Updates

Monitor position changes:

```php
$ws->subscribePrivatePositions(function ($data) {
    foreach ($data as $position) {
        echo "Symbol: {$position['symbol']}\n";
        echo "Side: {$position['side']}\n";
        echo "Size: {$position['size']}\n";
        echo "Entry Price: {$position['entryPrice']}\n";
        echo "Mark Price: {$position['markPrice']}\n";
        echo "Unrealized PnL: {$position['unrealisedPnl']}\n";
        echo "Leverage: {$position['leverage']}\n";
        echo "---\n";
    }
});
```

### Execution Updates

Track trade executions:

```php
$ws->subscribePrivateExecutions(function ($data) {
    foreach ($data as $execution) {
        echo "Execution ID: {$execution['execId']}\n";
        echo "Order ID: {$execution['orderId']}\n";
        echo "Symbol: {$execution['symbol']}\n";
        echo "Side: {$execution['side']}\n";
        echo "Exec Price: {$execution['execPrice']}\n";
        echo "Exec Qty: {$execution['execQty']}\n";
        echo "Exec Fee: {$execution['execFee']}\n";
        echo "Is Maker: " . ($execution['isMaker'] ? 'Yes' : 'No') . "\n";
        echo "---\n";
    }
});
```

### Wallet Updates

Monitor wallet balance changes:

```php
$ws->subscribePrivateWallet(function ($data) {
    foreach ($data as $wallet) {
        echo "Account Type: {$wallet['accountType']}\n";
        echo "Total Equity: {$wallet['totalEquity']}\n";
        echo "Available Balance: {$wallet['totalAvailableBalance']}\n";
        echo "Total PnL: {$wallet['totalPerpUPL']}\n";
        
        echo "Coins:\n";
        foreach ($wallet['coin'] as $coin) {
            echo "  {$coin['coin']}: {$coin['walletBalance']}\n";
        }
        echo "---\n";
    }
});
```

### All Private Channels

Subscribe to all private updates:

```php
$ws = new WebSocket([
    'api_key' => 'your_api_key',
    'secret_key' => 'your_secret_key',
]);

// Orders
$ws->subscribePrivateOrders(function ($data) {
    echo "Order update\n";
});

// Positions
$ws->subscribePrivatePositions(function ($data) {
    echo "Position update\n";
});

// Executions
$ws->subscribePrivateExecutions(function ($data) {
    echo "Execution update\n";
});

// Wallet
$ws->subscribePrivateWallet(function ($data) {
    echo "Wallet update\n";
});

$ws->run();
```

## Event Loop

### Running the Loop

The event loop processes WebSocket messages:

```php
$ws->subscribeOrderbook('BTCUSDT', 50, $handler);

echo "Starting WebSocket...\n";
$ws->run(); // Blocks here, processing messages

// Code after run() only executes when connection closes
echo "WebSocket stopped\n";
```

### Stopping the Loop

To stop the WebSocket:

```php
// In your handler
$ws->subscribeOrderbook('BTCUSDT', 50, function ($data) use ($ws) {
    static $count = 0;
    $count++;
    
    echo "Update #{$count}\n";
    
    // Stop after 100 updates
    if ($count >= 100) {
        $ws->close();
    }
});

$ws->run();
```

### Heartbeat

The client automatically sends ping messages every 20 seconds to keep the connection alive. No action needed!

### Reconnection

If the connection drops, you need to reconnect manually:

```php
function connectWebSocket() {
    $ws = new WebSocket(['testnet' => true]);
    
    $ws->subscribeOrderbook('BTCUSDT', 50, function ($data) use (&$ws) {
        try {
            processOrderbook($data);
        } catch (\Exception $e) {
            echo "Error: {$e->getMessage()}\n";
            $ws->close();
        }
    });
    
    try {
        $ws->run();
    } catch (\Exception $e) {
        echo "Connection error: {$e->getMessage()}\n";
        echo "Reconnecting in 5 seconds...\n";
        sleep(5);
        connectWebSocket(); // Reconnect
    }
}

connectWebSocket();
```

## Best Practices

### 1. Handle Errors Gracefully

```php
$ws->subscribeOrderbook('BTCUSDT', 50, function ($data) {
    try {
        processOrderbook($data);
    } catch (\Exception $e) {
        error_log("Error processing orderbook: " . $e->getMessage());
        // Don't throw - keep connection alive
    }
});
```

### 2. Limit Subscriptions

Don't subscribe to too many topics:

```php
// ❌ Bad - Too many subscriptions
for ($i = 0; $i < 100; $i++) {
    $ws->subscribe(["tickers.SYMBOL{$i}"], $handler);
}

// ✅ Good - Subscribe to what you need
$ws->subscribe(['tickers.BTCUSDT', 'tickers.ETHUSDT'], $handler);
```

### 3. Use Separate Handlers

Use different handlers for different data:

```php
$ws->subscribeOrderbook('BTCUSDT', 50, function ($data) {
    updateOrderbookDisplay($data);
});

$ws->subscribe(['publicTrade.BTCUSDT'], function ($data) {
    updateTradeHistory($data);
});

$ws->subscribePrivateOrders(function ($data) {
    updateMyOrders($data);
});
```

### 4. Buffer Updates

Don't process every update immediately:

```php
$buffer = [];
$lastProcess = time();

$ws->subscribeOrderbook('BTCUSDT', 50, function ($data) use (&$buffer, &$lastProcess) {
    $buffer[] = $data;
    
    // Process every second
    if (time() - $lastProcess >= 1) {
        processBufferedUpdates($buffer);
        $buffer = [];
        $lastProcess = time();
    }
});
```

### 5. Log Important Events

```php
use Illuminate\Support\Facades\Log;

$ws->subscribePrivateOrders(function ($data) {
    foreach ($data as $order) {
        if ($order['orderStatus'] === 'Filled') {
            Log::info('Order filled', [
                'order_id' => $order['orderId'],
                'symbol' => $order['symbol'],
                'price' => $order['avgPrice'],
                'qty' => $order['cumExecQty'],
            ]);
        }
    }
});
```

### 6. Validate Data

Always validate received data:

```php
$ws->subscribeOrderbook('BTCUSDT', 50, function ($data) {
    if (!isset($data['b']) || !isset($data['a'])) {
        error_log('Invalid orderbook data received');
        return;
    }
    
    if (empty($data['b']) || empty($data['a'])) {
        error_log('Empty orderbook received');
        return;
    }
    
    // Process valid data
    processOrderbook($data);
});
```

### 7. Use Testnet for Development

Test WebSocket connections with testnet:

```php
$ws = new WebSocket([
    'api_key' => env('ZOOMEX_TESTNET_API_KEY'),
    'secret_key' => env('ZOOMEX_TESTNET_SECRET_KEY'),
    'testnet' => true,
]);
```

## Complete Example

Here's a complete trading bot skeleton:

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use Tigusigalpa\Zoomex\WebSocket;

class TradingBot
{
    private WebSocket $ws;
    private array $orderbook = [];
    private array $positions = [];
    
    public function __construct()
    {
        $this->ws = new WebSocket([
            'api_key' => getenv('ZOOMEX_API_KEY'),
            'secret_key' => getenv('ZOOMEX_SECRET_KEY'),
            'testnet' => true,
        ]);
    }
    
    public function start(): void
    {
        // Subscribe to orderbook
        $this->ws->subscribeOrderbook('BTCUSDT', 50, function ($data) {
            $this->handleOrderbook($data);
        });
        
        // Subscribe to positions
        $this->ws->subscribePrivatePositions(function ($data) {
            $this->handlePositions($data);
        });
        
        // Subscribe to orders
        $this->ws->subscribePrivateOrders(function ($data) {
            $this->handleOrders($data);
        });
        
        echo "Trading bot started...\n";
        $this->ws->run();
    }
    
    private function handleOrderbook(array $data): void
    {
        $this->orderbook = $data;
        
        // Get best bid/ask
        $bestBid = (float)$data['b'][0][0];
        $bestAsk = (float)$data['a'][0][0];
        $spread = $bestAsk - $bestBid;
        
        echo "Spread: {$spread}\n";
        
        // Your trading logic here
        $this->checkTradingSignals($bestBid, $bestAsk);
    }
    
    private function handlePositions(array $data): void
    {
        foreach ($data as $position) {
            $this->positions[$position['symbol']] = $position;
            
            echo "Position: {$position['symbol']} ";
            echo "Size: {$position['size']} ";
            echo "PnL: {$position['unrealisedPnl']}\n";
        }
    }
    
    private function handleOrders(array $data): void
    {
        foreach ($data as $order) {
            echo "Order {$order['orderId']}: {$order['orderStatus']}\n";
            
            if ($order['orderStatus'] === 'Filled') {
                $this->onOrderFilled($order);
            }
        }
    }
    
    private function checkTradingSignals(float $bid, float $ask): void
    {
        // Implement your trading strategy
    }
    
    private function onOrderFilled(array $order): void
    {
        // Handle filled orders
        echo "Order filled: {$order['symbol']} @ {$order['avgPrice']}\n";
    }
}

// Run the bot
$bot = new TradingBot();
$bot->start();
```

## Next Steps

- **[Market Data API](Market-Data-API)** - REST market data endpoints
- **[Trading API](Trading-API)** - Place orders via REST
- **[Code Examples](Code-Examples)** - More WebSocket examples
- **[Advanced Features](Advanced-Features)** - Advanced WebSocket patterns

## Troubleshooting

### Connection Issues

If WebSocket won't connect:
- Check your internet connection
- Verify API credentials
- Ensure firewall allows WebSocket connections
- Try testnet first

### Authentication Failures

If private channels fail:
- Verify API key has correct permissions
- Check API key is for correct environment (testnet/mainnet)
- Ensure secret key is correct

### Missing Updates

If you're not receiving updates:
- Check subscription was successful
- Verify handler is being called
- Check for errors in handler
- Ensure event loop is running

For more help, see [Troubleshooting](Troubleshooting).
