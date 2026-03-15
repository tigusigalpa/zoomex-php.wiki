Manage positions, leverage, margin, and risk settings.

## Get Position Info

```php
use Tigusigalpa\Zoomex\DTO\Position\GetPositionInfoRequest;
use Tigusigalpa\Zoomex\Enums\Category;

$positions = $client->position()->getPositionInfo(
    new GetPositionInfoRequest(category: Category::LINEAR, symbol: 'BTCUSDT')
);

foreach ($positions['list'] as $pos) {
    echo "Symbol: {$pos['symbol']}\n";
    echo "Size: {$pos['size']}\n";
    echo "Side: {$pos['side']}\n";
    echo "Entry: {$pos['avgPrice']}\n";
    echo "Unrealized PnL: {$pos['unrealisedPnl']}\n";
}
```

## Set Leverage

```php
use Tigusigalpa\Zoomex\DTO\Position\SetLeverageRequest;

$result = $client->position()->setLeverage(new SetLeverageRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    buyLeverage: '10',
    sellLeverage: '10'
));
```

## Switch Margin Mode

Switch between cross and isolated margin.

```php
use Tigusigalpa\Zoomex\DTO\Position\SwitchIsolatedRequest;
use Tigusigalpa\Zoomex\Enums\MarginMode;

$result = $client->position()->switchIsolated(new SwitchIsolatedRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    tradeMode: MarginMode::ISOLATED_MARGIN,
    buyLeverage: '10',
    sellLeverage: '10'
));
```

## Set TP/SL Mode

```php
use Tigusigalpa\Zoomex\DTO\Position\SetTpSlModeRequest;
use Tigusigalpa\Zoomex\Enums\TpSlMode;

$result = $client->position()->setTpSlMode(new SetTpSlModeRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    tpSlMode: TpSlMode::FULL
));
```

## Set Trading Stop

Add or modify TP/SL for existing position.

```php
use Tigusigalpa\Zoomex\DTO\Position\SetTradingStopRequest;

$result = $client->position()->setTradingStop(new SetTradingStopRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    takeProfit: '55000',
    stopLoss: '48000',
    tpSlMode: TpSlMode::FULL
));
```

## Add/Reduce Margin

```php
use Tigusigalpa\Zoomex\DTO\Position\AddOrReduceMarginRequest;

// Add margin
$result = $client->position()->addOrReduceMargin(new AddOrReduceMarginRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    margin: '100'
));

// Reduce margin (negative value)
$result = $client->position()->addOrReduceMargin(new AddOrReduceMarginRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    margin: '-50'
));
```

## Get Closed PnL

```php
use Tigusigalpa\Zoomex\DTO\Position\GetClosedPnlRequest;

$pnl = $client->position()->getClosedPnl(new GetClosedPnlRequest(
    category: Category::LINEAR,
    symbol: 'BTCUSDT',
    limit: 50
));

foreach ($pnl['list'] as $record) {
    echo "Closed PnL: {$record['closedPnl']}\n";
}
```

## Common Patterns

### Monitor position PnL

```php
function monitorPosition($symbol) {
    $positions = $client->position()->getPositionInfo(
        new GetPositionInfoRequest(category: Category::LINEAR, symbol: $symbol)
    );
    
    if (empty($positions['list'])) {
        echo "No position\n";
        return;
    }
    
    $pos = $positions['list'][0];
    $pnl = (float)$pos['unrealisedPnl'];
    $pnlPercent = ((float)$pos['markPrice'] - (float)$pos['avgPrice']) 
                  / (float)$pos['avgPrice'] * 100;
    
    echo "PnL: {$pnl} ({$pnlPercent}%)\n";
}
```

### Auto-adjust leverage based on volatility

```php
function adjustLeverage($symbol, $volatility) {
    $leverage = match(true) {
        $volatility > 5 => '5',
        $volatility > 3 => '10',
        default => '20'
    };
    
    $client->position()->setLeverage(new SetLeverageRequest(
        category: Category::LINEAR,
        symbol: $symbol,
        buyLeverage: $leverage,
        sellLeverage: $leverage
    ));
}
```

## Next Steps

- [Trading API](Trading-API) - Place orders
- [Account & Asset Management](Account-Asset-Management) - Check balance
