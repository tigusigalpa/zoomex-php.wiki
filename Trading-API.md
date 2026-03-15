Complete guide to trading operations.

## Overview

The Trading API lets you place, modify, and cancel orders. All endpoints require authentication.

## Place Order

Create a new order.

### Basic limit order

```php
use Tigusigalpa\Zoomex\DTO\Trade\PlaceOrderRequest;
use Tigusigalpa\Zoomex\Enums\{Category, OrderSide, OrderType, TimeInForce};

$order = $client->trade()->placeOrder(new PlaceOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    side: OrderSide::BUY,
    orderType: OrderType::LIMIT,
    qty: '0.01',
    price: '50000',
    timeInForce: TimeInForce::GTC
));

echo "Order ID: {$order['orderId']}\n";
```

### Market order

```php
$order = $client->trade()->placeOrder(new PlaceOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    side: OrderSide::SELL,
    orderType: OrderType::MARKET,
    qty: '0.01'
));
```

### Order with TP/SL

```php
$order = $client->trade()->placeOrder(new PlaceOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    side: OrderSide::BUY,
    orderType: OrderType::LIMIT,
    qty: '0.01',
    price: '50000',
    timeInForce: TimeInForce::GTC,
    takeProfit: '55000',
    stopLoss: '48000'
));
```

### Order with custom ID

```php
$order = $client->trade()->placeOrder(new PlaceOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    side: OrderSide::BUY,
    orderType: OrderType::LIMIT,
    qty: '0.01',
    price: '50000',
    orderLinkId: 'my-custom-id-123'
));
```

## Amend Order

Modify an existing order.

```php
use Tigusigalpa\Zoomex\DTO\Trade\AmendOrderRequest;

$result = $client->trade()->amendOrder(new AmendOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    orderId: '1234567890',
    qty: '0.02',
    price: '51000'
));
```

## Cancel Order

Cancel a single order.

```php
use Tigusigalpa\Zoomex\DTO\Trade\CancelOrderRequest;

$result = $client->trade()->cancelOrder(new CancelOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    orderId: '1234567890'
));
```

Cancel by custom ID:

```php
$result = $client->trade()->cancelOrder(new CancelOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    orderLinkId: 'my-custom-id-123'
));
```

## Cancel All Orders

Cancel all open orders for a symbol.

```php
use Tigusigalpa\Zoomex\DTO\Trade\CancelAllOrdersRequest;

$result = $client->trade()->cancelAllOrders(new CancelAllOrdersRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT'
));
```

## Get Open Orders

Fetch current open orders.

```php
use Tigusigalpa\Zoomex\DTO\Trade\GetOpenOrdersRequest;

$orders = $client->trade()->getOpenOrders(new GetOpenOrdersRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT'
));

foreach ($orders['list'] as $order) {
    echo "{$order['orderId']}: {$order['side']} {$order['qty']} @ {$order['price']}\n";
}
```

Filter by order status:

```php
use Tigusigalpa\Zoomex\Enums\OrderStatus;

$orders = $client->trade()->getOpenOrders(new GetOpenOrdersRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    orderStatus: OrderStatus::PARTIALLY_FILLED
));
```

## Get Order History

Fetch historical orders.

```php
use Tigusigalpa\Zoomex\DTO\Trade\GetOrderHistoryRequest;

$history = $client->trade()->getOrderHistory(new GetOrderHistoryRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    limit: 50
));
```

With time range:

```php
$history = $client->trade()->getOrderHistory(new GetOrderHistoryRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    startTime: strtotime('-7 days') * 1000,
    endTime: time() * 1000
));
```

Pagination:

```php
$cursor = null;
$allOrders = [];

do {
    $history = $client->trade()->getOrderHistory(new GetOrderHistoryRequest(
        category: Category::LINEAR,
        limit: 50,
        cursor: $cursor
    ));
    
    $allOrders = array_merge($allOrders, $history['list']);
    $cursor = $history['nextPageCursor'] ?? null;
} while ($cursor);
```

## Get Trade History

Fetch execution history.

```php
use Tigusigalpa\Zoomex\DTO\Trade\GetTradeHistoryRequest;

$trades = $client->trade()->getTradeHistory(new GetTradeHistoryRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    limit: 50
));

foreach ($trades['list'] as $trade) {
    echo "Exec: {$trade['execPrice']} x {$trade['execQty']}\n";
}
```

## Common Patterns

### Retry failed orders

```php
$maxRetries = 3;
$attempt = 0;

while ($attempt < $maxRetries) {
    try {
        $order = $client->trade()->placeOrder($request);
        break;
    } catch (ZoomexApiException $e) {
        $attempt++;
        if ($attempt >= $maxRetries) throw $e;
        sleep(1);
    }
}
```

### Check order status

```php
function waitForOrderFill($orderId, $timeout = 60) {
    $start = time();
    
    while (time() - $start < $timeout) {
        $orders = $client->trade()->getOpenOrders(
            new GetOpenOrdersRequest(category: Category::LINEAR)
        );
        
        $order = array_filter($orders['list'], 
            fn($o) => $o['orderId'] === $orderId
        );
        
        if (empty($order)) {
            return true; // Order filled or cancelled
        }
        
        sleep(1);
    }
    
    return false; // Timeout
}
```

### Batch order placement

```php
$symbols = ['BTCUSDT', 'ETHUSDT', 'SOLUSDT'];
$orders = [];

foreach ($symbols as $symbol) {
    try {
        $order = $client->trade()->placeOrder(new PlaceOrderRequest(
            category: Category::LINEAR,
            symbol: $symbol,
            side: OrderSide::BUY,
            orderType: OrderType::MARKET,
            qty: '0.01'
        ));
        $orders[$symbol] = $order;
    } catch (ZoomexApiException $e) {
        echo "Failed {$symbol}: {$e->retMsg}\n";
    }
}
```

## Error Handling

```php
use Tigusigalpa\Zoomex\Exceptions\ZoomexApiException;

try {
    $order = $client->trade()->placeOrder($request);
} catch (ZoomexApiException $e) {
    match ($e->retCode) {
        10001 => throw new \Exception('Invalid API key'),
        110001 => throw new \Exception('Order price out of range'),
        110003 => throw new \Exception('Insufficient balance'),
        110004 => throw new \Exception('Invalid order quantity'),
        default => throw $e
    };
}
```

## Next Steps

- [Position Management](Position-Management) - Manage positions and leverage
- [Market Data API](Market-Data-API) - Get market data before trading
- [Error Handling](Error-Handling) - Handle errors properly
