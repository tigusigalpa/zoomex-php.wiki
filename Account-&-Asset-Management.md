Manage wallet, deposits, withdrawals, and transfers.

## Get Wallet Balance

```php
use Tigusigalpa\Zoomex\DTO\Account\GetWalletBalanceRequest;
use Tigusigalpa\Zoomex\Enums\AccountType;

$balance = $client->account()->getWalletBalance(
    new GetWalletBalanceRequest(accountType: AccountType::CONTRACT)
);

foreach ($balance['list'] as $account) {
    echo "Total Equity: {$account['totalEquity']}\n";
    echo "Available: {$account['totalAvailableBalance']}\n";
    
    foreach ($account['coin'] as $coin) {
        echo "{$coin['coin']}: {$coin['walletBalance']}\n";
    }
}
```

## Get Fee Rate

```php
use Tigusigalpa\Zoomex\DTO\Account\GetFeeRateRequest;

$fees = $client->account()->getFeeRate(
    new GetFeeRateRequest(category: Category::LINEAR, symbol: 'BTCUSDT')
);

echo "Maker: {$fees['list'][0]['makerFeeRate']}\n";
echo "Taker: {$fees['list'][0]['takerFeeRate']}\n";
```

## Get Account Info

```php
use Tigusigalpa\Zoomex\DTO\Account\GetAccountInfoRequest;

$info = $client->account()->getAccountInfo(new GetAccountInfoRequest());
```

## Asset Operations

### Get Coin Info

```php
use Tigusigalpa\Zoomex\DTO\Asset\GetCoinInfoRequest;

$coins = $client->asset()->getCoinInfo(new GetCoinInfoRequest(coin: 'USDT'));
```

### Get Deposit Records

```php
use Tigusigalpa\Zoomex\DTO\Asset\GetDepositRecordsRequest;

$deposits = $client->asset()->getDepositRecords(
    new GetDepositRecordsRequest(coin: 'USDT', limit: 50)
);
```

### Get Withdrawal Records

```php
use Tigusigalpa\Zoomex\DTO\Asset\GetWithdrawalRecordsRequest;

$withdrawals = $client->asset()->getWithdrawalRecords(
    new GetWithdrawalRecordsRequest(coin: 'USDT', limit: 50)
);
```

### Withdraw

```php
use Tigusigalpa\Zoomex\DTO\Asset\WithdrawRequest;

$result = $client->asset()->withdraw(new WithdrawRequest(
    coin: 'USDT',
    chain: 'ETH',
    address: '0x...',
    amount: '100'
));
```

### Cancel Withdrawal

```php
use Tigusigalpa\Zoomex\DTO\Asset\CancelWithdrawalRequest;

$result = $client->asset()->cancelWithdrawal(
    new CancelWithdrawalRequest(id: 'withdrawal_id')
);
```

### Internal Transfer

```php
use Tigusigalpa\Zoomex\DTO\Asset\CreateInternalTransferRequest;

$result = $client->asset()->createInternalTransfer(new CreateInternalTransferRequest(
    transferId: uniqid(),
    coin: 'USDT',
    amount: '100',
    fromAccountType: AccountType::SPOT,
    toAccountType: AccountType::CONTRACT
));
```

## Next Steps

- [Trading API](Trading-API) - Start trading
- [Position Management](Position-Management) - Manage positions
