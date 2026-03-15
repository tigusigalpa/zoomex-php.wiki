All available enums and their values.

## Category

Product category for trading.

```php
use Tigusigalpa\Zoomex\Enums\Category;

Category::LINEAR    // 'linear'   - USDT perpetual
Category::INVERSE   // 'inverse'  - Inverse perpetual
Category::SPOT      // 'spot'     - Spot trading
Category::OPTION    // 'option'   - Options
```

### Usage

```php
$request = new GetTickersRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT'
);
```

## OrderSide

Buy or sell direction.

```php
use Tigusigalpa\Zoomex\Enums\OrderSide;

OrderSide::BUY     // 'Buy'
OrderSide::SELL    // 'Sell'
```

### Usage

```php
$request = new PlaceOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    side: OrderSide::BUY,
    orderType: OrderType::MARKET,
    qty: '0.01'
);
```

## OrderType

Order execution type.

```php
use Tigusigalpa\Zoomex\Enums\OrderType;

OrderType::LIMIT    // 'Limit'  - Limit order
OrderType::MARKET   // 'Market' - Market order
```

### Usage

```php
// Market order
$request = new PlaceOrderRequest(
    orderType: OrderType::MARKET,
    qty: '0.01'
);

// Limit order
$request = new PlaceOrderRequest(
    orderType: OrderType::LIMIT,
    qty: '0.01',
    price: '50000'
);
```

## TimeInForce

How long order remains active.

```php
use Tigusigalpa\Zoomex\Enums\TimeInForce;

TimeInForce::GTC        // 'GTC'      - Good Till Cancel
TimeInForce::IOC        // 'IOC'      - Immediate Or Cancel
TimeInForce::FOK        // 'FOK'      - Fill Or Kill
TimeInForce::POST_ONLY  // 'PostOnly' - Post Only (maker only)
```

### Usage

```php
// GTC - stays until filled or cancelled
$request = new PlaceOrderRequest(
    orderType: OrderType::LIMIT,
    timeInForce: TimeInForce::GTC
);

// IOC - fill immediately or cancel
$request = new PlaceOrderRequest(
    orderType: OrderType::LIMIT,
    timeInForce: TimeInForce::IOC
);

// POST_ONLY - only maker orders
$request = new PlaceOrderRequest(
    orderType: OrderType::LIMIT,
    timeInForce: TimeInForce::POST_ONLY
);
```

## OrderStatus

Current order state.

```php
use Tigusigalpa\Zoomex\Enums\OrderStatus;

OrderStatus::NEW               // 'New'
OrderStatus::PARTIALLY_FILLED  // 'PartiallyFilled'
OrderStatus::FILLED            // 'Filled'
OrderStatus::CANCELLED         // 'Cancelled'
OrderStatus::REJECTED          // 'Rejected'
```

### Usage

```php
$request = new GetOrderHistoryRequest(
    category: Category::LINEAR,
    orderStatus: OrderStatus::FILLED
);
```

## AccountType

Account/wallet type.

```php
use Tigusigalpa\Zoomex\Enums\AccountType;

AccountType::CONTRACT  // 'CONTRACT' - Derivatives account
AccountType::SPOT      // 'SPOT'     - Spot account
AccountType::FUND      // 'FUND'     - Funding account
AccountType::UNIFIED   // 'UNIFIED'  - Unified trading account
```

### Usage

```php
$request = new GetWalletBalanceRequest(
    accountType: AccountType::CONTRACT
);
```

## PositionMode

Position mode for hedging.

```php
use Tigusigalpa\Zoomex\Enums\PositionMode;

PositionMode::MERGED_SINGLE  // 'MergedSingle' - One-way mode
PositionMode::BOTH_SIDE      // 'BothSide'     - Hedge mode
```

### Usage

```php
$request = new SwitchPositionModeRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    mode: PositionMode::BOTH_SIDE
);
```

## MarginMode

Margin type for positions.

```php
use Tigusigalpa\Zoomex\Enums\MarginMode;

MarginMode::ISOLATED_MARGIN  // 'ISOLATED_MARGIN' - Isolated margin
MarginMode::REGULAR_MARGIN   // 'REGULAR_MARGIN'  - Cross margin
```

### Usage

```php
$request = new SwitchIsolatedRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    tradeMode: MarginMode::ISOLATED_MARGIN,
    buyLeverage: '10',
    sellLeverage: '10'
);
```

## TpSlMode

Take profit / stop loss mode.

```php
use Tigusigalpa\Zoomex\Enums\TpSlMode;

TpSlMode::FULL     // 'Full'    - Full position TP/SL
TpSlMode::PARTIAL  // 'Partial' - Partial position TP/SL
```

### Usage

```php
$request = new SetTpSlModeRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    tpSlMode: TpSlMode::FULL
);
```

## Interval

Kline/candlestick intervals.

```php
use Tigusigalpa\Zoomex\Enums\Interval;

// Minutes
Interval::ONE_MINUTE       // '1'   - 1 minute
Interval::THREE_MINUTES    // '3'   - 3 minutes
Interval::FIVE_MINUTES     // '5'   - 5 minutes
Interval::FIFTEEN_MINUTES  // '15'  - 15 minutes
Interval::THIRTY_MINUTES   // '30'  - 30 minutes

// Hours
Interval::ONE_HOUR         // '60'  - 1 hour
Interval::TWO_HOURS        // '120' - 2 hours
Interval::FOUR_HOURS       // '240' - 4 hours
Interval::SIX_HOURS        // '360' - 6 hours
Interval::TWELVE_HOURS     // '720' - 12 hours

// Days/Weeks/Months
Interval::ONE_DAY          // 'D'   - 1 day
Interval::ONE_WEEK         // 'W'   - 1 week
Interval::ONE_MONTH        // 'M'   - 1 month
```

### Usage

```php
// 1-hour klines
$request = new GetKlineRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    interval: Interval::ONE_HOUR
);

// Daily klines
$request = new GetKlineRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    interval: Interval::ONE_DAY
);
```

## Using Enums

### Type safety

```php
// ✅ Correct - uses enum
$request = new PlaceOrderRequest(
    side: OrderSide::BUY,
    orderType: OrderType::LIMIT
);

// ❌ Wrong - strings won't work
$request = new PlaceOrderRequest(
    side: 'Buy',        // Error!
    orderType: 'Limit'  // Error!
);
```

### Get enum value

```php
$side = OrderSide::BUY;
echo $side->value;  // 'Buy'

$interval = Interval::ONE_HOUR;
echo $interval->value;  // '60'
```

### Create from value

```php
$side = OrderSide::from('Buy');  // OrderSide::BUY

// Safe version (returns null if invalid)
$side = OrderSide::tryFrom('Invalid');  // null
```

### All cases

```php
$allSides = OrderSide::cases();
// [OrderSide::BUY, OrderSide::SELL]

foreach (OrderSide::cases() as $side) {
    echo $side->value . "\n";
}
```

### Match expressions

```php
$message = match($order['side']) {
    OrderSide::BUY->value => 'Buying',
    OrderSide::SELL->value => 'Selling',
};
```

## Common Combinations

### Market buy order

```php
new PlaceOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    side: OrderSide::BUY,
    orderType: OrderType::MARKET,
    qty: '0.01'
);
```

### Limit sell order with GTC

```php
new PlaceOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    side: OrderSide::SELL,
    orderType: OrderType::LIMIT,
    qty: '0.01',
    price: '60000',
    timeInForce: TimeInForce::GTC
);
```

### Post-only limit order

```php
new PlaceOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    side: OrderSide::BUY,
    orderType: OrderType::LIMIT,
    qty: '0.01',
    price: '50000',
    timeInForce: TimeInForce::POST_ONLY
);
```

## Next Steps

- [DTOs Reference](DTOs-Reference) - Request DTOs
- [Trading API](Trading-API) - Use enums in trading
- [Code Examples](Code-Examples) - See enums in action
