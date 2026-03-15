Complete reference for all Data Transfer Objects (request DTOs).

## What are DTOs?

DTOs (Data Transfer Objects) are type-safe classes representing API requests. They provide:
- Type safety with PHP 8.1+ constructor promotion
- IDE auto-completion
- Required parameter validation
- Clean, readable code

## Market DTOs

### GetKlineRequest

Get kline/candlestick data.

```php
use Tigusigalpa\Zoomex\DTO\Market\GetKlineRequest;

new GetKlineRequest(
    category: Category,      // Required
    symbol: string,          // Required
    interval: Interval,      // Required
    start: ?int = null,      // Optional - Start timestamp (ms)
    end: ?int = null,        // Optional - End timestamp (ms)
    limit: ?int = null       // Optional - Max 200, default 200
);
```

### GetInstrumentsInfoRequest

Get instrument specifications.

```php
new GetInstrumentsInfoRequest(
    category: Category,      // Required
    symbol: ?string = null,  // Optional - Specific symbol
    baseCoin: ?string = null,
    limit: ?int = null,
    cursor: ?string = null
);
```

### GetOrderbookRequest

Get current orderbook.

```php
new GetOrderbookRequest(
    category: Category,      // Required
    symbol: string,          // Required
    limit: ?int = null       // Optional - Max 200
);
```

### GetTickersRequest

Get ticker data.

```php
new GetTickersRequest(
    category: Category,        // Required
    symbol: ?string = null,    // Optional
    baseCoin: ?string = null,
    expDate: ?string = null
);
```

### GetFundingRateHistoryRequest

Get funding rate history.

```php
new GetFundingRateHistoryRequest(
    category: Category,        // Required
    symbol: string,            // Required
    startTime: ?int = null,
    endTime: ?int = null,
    limit: ?int = null
);
```

### GetPublicTradingHistoryRequest

Get recent public trades.

```php
new GetPublicTradingHistoryRequest(
    category: Category,        // Required
    symbol: string,            // Required
    baseCoin: ?string = null,
    limit: ?int = null
);
```

### GetRiskLimitRequest

Get risk limit info.

```php
new GetRiskLimitRequest(
    category: Category,        // Required
    symbol: ?string = null
);
```

## Trade DTOs

### PlaceOrderRequest

Place a new order.

```php
new PlaceOrderRequest(
    category: Category,              // Required
    symbol: string,                  // Required
    side: OrderSide,                 // Required - BUY or SELL
    orderType: OrderType,            // Required - LIMIT or MARKET
    qty: string,                     // Required
    price: ?string = null,           // Required for LIMIT
    timeInForce: ?TimeInForce = null,
    orderLinkId: ?string = null,     // Custom order ID
    takeProfit: ?string = null,
    stopLoss: ?string = null,
    tpTriggerBy: ?string = null,
    slTriggerBy: ?string = null,
    reduceOnly: ?bool = null,
    closeOnTrigger: ?bool = null,
    positionIdx: ?int = null
);
```

### AmendOrderRequest

Modify existing order.

```php
new AmendOrderRequest(
    category: Category,              // Required
    symbol: string,                  // Required
    orderId: ?string = null,         // orderId or orderLinkId required
    orderLinkId: ?string = null,
    qty: ?string = null,
    price: ?string = null,
    takeProfit: ?string = null,
    stopLoss: ?string = null,
    tpTriggerBy: ?string = null,
    slTriggerBy: ?string = null
);
```

### CancelOrderRequest

Cancel an order.

```php
new CancelOrderRequest(
    category: Category,              // Required
    symbol: string,                  // Required
    orderId: ?string = null,         // orderId or orderLinkId required
    orderLinkId: ?string = null
);
```

### GetOpenOrdersRequest

Get open orders.

```php
new GetOpenOrdersRequest(
    category: Category,              // Required
    symbol: ?string = null,
    baseCoin: ?string = null,
    settleCoin: ?string = null,
    orderId: ?string = null,
    orderLinkId: ?string = null,
    openOnly: ?int = null,
    orderFilter: ?string = null,
    limit: ?int = null,
    cursor: ?string = null
);
```

### CancelAllOrdersRequest

Cancel all orders.

```php
new CancelAllOrdersRequest(
    category: Category,              // Required
    symbol: ?string = null,
    baseCoin: ?string = null,
    settleCoin: ?string = null
);
```

### GetOrderHistoryRequest

Get order history.

```php
new GetOrderHistoryRequest(
    category: Category,              // Required
    symbol: ?string = null,
    baseCoin: ?string = null,
    orderId: ?string = null,
    orderLinkId: ?string = null,
    orderFilter: ?string = null,
    orderStatus: ?OrderStatus = null,
    startTime: ?int = null,
    endTime: ?int = null,
    limit: ?int = null,
    cursor: ?string = null
);
```

### GetTradeHistoryRequest

Get execution history.

```php
new GetTradeHistoryRequest(
    category: Category,              // Required
    symbol: ?string = null,
    orderId: ?string = null,
    orderLinkId: ?string = null,
    baseCoin: ?string = null,
    startTime: ?int = null,
    endTime: ?int = null,
    execType: ?string = null,
    limit: ?int = null,
    cursor: ?string = null
);
```

## Position DTOs

### GetPositionInfoRequest

Get position info.

```php
new GetPositionInfoRequest(
    category: Category,              // Required
    symbol: ?string = null,
    baseCoin: ?string = null,
    settleCoin: ?string = null,
    limit: ?int = null,
    cursor: ?string = null
);
```

### SetLeverageRequest

Set leverage.

```php
new SetLeverageRequest(
    category: Category,              // Required
    symbol: string,                  // Required
    buyLeverage: string,             // Required
    sellLeverage: string             // Required
);
```

### SwitchIsolatedRequest

Switch margin mode.

```php
new SwitchIsolatedRequest(
    category: Category,              // Required
    symbol: string,                  // Required
    tradeMode: MarginMode,           // Required
    buyLeverage: string,             // Required
    sellLeverage: string             // Required
);
```

### SetTpSlModeRequest

Set TP/SL mode.

```php
new SetTpSlModeRequest(
    category: Category,              // Required
    symbol: string,                  // Required
    tpSlMode: TpSlMode               // Required
);
```

### SwitchPositionModeRequest

Switch position mode.

```php
new SwitchPositionModeRequest(
    category: Category,              // Required
    symbol: string,                  // Required
    mode: PositionMode               // Required
);
```

### SetTradingStopRequest

Set trading stop (TP/SL).

```php
new SetTradingStopRequest(
    category: Category,              // Required
    symbol: string,                  // Required
    takeProfit: ?string = null,
    stopLoss: ?string = null,
    trailingStop: ?string = null,
    tpTriggerBy: ?string = null,
    slTriggerBy: ?string = null,
    activePrice: ?string = null,
    tpSlMode: ?TpSlMode = null,
    tpSize: ?string = null,
    slSize: ?string = null,
    positionIdx: ?int = null
);
```

### AddOrReduceMarginRequest

Add or reduce margin.

```php
new AddOrReduceMarginRequest(
    category: Category,              // Required
    symbol: string,                  // Required
    margin: string,                  // Required - Positive to add, negative to reduce
    positionIdx: ?int = null
);
```

## Account DTOs

### GetWalletBalanceRequest

Get wallet balance.

```php
new GetWalletBalanceRequest(
    accountType: AccountType,        // Required
    coin: ?string = null
);
```

### GetFeeRateRequest

Get fee rate.

```php
new GetFeeRateRequest(
    category: Category,              // Required
    symbol: ?string = null,
    baseCoin: ?string = null
);
```

### GetAccountInfoRequest

Get account info.

```php
new GetAccountInfoRequest();  // No parameters
```

## Asset DTOs

### GetDepositRecordsRequest

Get deposit records.

```php
new GetDepositRecordsRequest(
    coin: ?string = null,
    startTime: ?int = null,
    endTime: ?int = null,
    limit: ?int = null,
    cursor: ?string = null
);
```

### GetWithdrawalRecordsRequest

Get withdrawal records.

```php
new GetWithdrawalRecordsRequest(
    coin: ?string = null,
    withdrawId: ?string = null,
    startTime: ?int = null,
    endTime: ?int = null,
    limit: ?int = null,
    cursor: ?string = null
);
```

### WithdrawRequest

Create withdrawal.

```php
new WithdrawRequest(
    coin: string,                    // Required
    chain: string,                   // Required
    address: string,                 // Required
    amount: string,                  // Required
    tag: ?string = null,
    forceChain: ?bool = null,
    accountType: ?string = null
);
```

### CreateInternalTransferRequest

Create internal transfer.

```php
new CreateInternalTransferRequest(
    transferId: string,              // Required - Unique ID
    coin: string,                    // Required
    amount: string,                  // Required
    fromAccountType: AccountType,    // Required
    toAccountType: AccountType       // Required
);
```

## Using DTOs

### Named parameters

```php
// ✅ Clear and readable
$request = new PlaceOrderRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    side: OrderSide::BUY,
    orderType: OrderType::LIMIT,
    qty: '0.01',
    price: '50000'
);
```

### Optional parameters

```php
// Only required parameters
$request = new GetTickersRequest(
    category: Category::LINEAR
);

// With optional parameter
$request = new GetTickersRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT'
);
```

### Convert to array

```php
$request = new PlaceOrderRequest(...);
$array = $request->toArray();

// Result:
// [
//     'category' => 'linear',
//     'symbol' => 'BTCUSDT',
//     'side' => 'Buy',
//     'orderType' => 'Limit',
//     'qty' => '0.01',
//     'price' => '50000'
// ]
```

## Next Steps

- [Enums Reference](Enums-Reference) - Available enums
- [Trading API](Trading-API) - Use DTOs in trading
- [Code Examples](Code-Examples) - See DTOs in action
