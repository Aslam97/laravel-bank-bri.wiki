By default, this api uses the `account_number` value from config. if you want to have a different `account_number` without updating config file. you can manually set it like this.

```php
$bri->setAccountNumber($accountNumber)

->accountTransactionHistory('2019-12-25', '2019-12-25')->toJson();
->accountInformation()->toJson();
```

### Account Information

This API is used to check your company account information, including account name, balance, and status.

```php
$bri = briapi()->setToken($token);
$accountInformation = $bri->accountInformation()->toJson();
```

### Transaction History

This API will display the transaction history of your company account with a maximum period of one month for each request.

```php
$bri = briapi()->setToken($token);

/**
* @param string $startDate FORMAT (Y-m-d)
* @param string $endDate FORMAT (Y-m-d)
*/
$accountTransactionHistory = $bri->accountTransactionHistory('2019-12-25', '2019-12-25')->toJson();
```