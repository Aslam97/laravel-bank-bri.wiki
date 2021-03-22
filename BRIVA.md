## API BRIVA (BRI Virtual Account)

- [Create BRIVA](#create-briva)
- [Show BRIVA](#show-briva)
- [Update BRIVA](#update-briva)
- [Delete BRIVA](#delete-briva)
- [Get Status](#get-status)
- [Update Status](#update-status)
- [Get Report](#get-report)
- [Get Report Time](#get-report-time)

By default, this api uses the `institution_code` value from config. if you want to have a different `institution_code` without updating config file. you can manually set it like this.

```php
briapi()->setInstitutionCode($institutionCode);
```

### Create BRIVA
Create a new BRI virtual account.

```php
/**
* @param array
*/
$createBriva = $bri->createBriva([
    'brivaNo' => '77777',
    'custCode' => '123456789115',
    'nama' => 'Sabrina',
    'amount' => '100000',
    'keterangan' => 'Testing BRIVA',
    'expiredDate' => '2020-02-27 23:59:00',
])->toJson();
```

### Show BRIVA
Get virtual account information that has been created.

```php
/*
* @param string $brivaNo
* @param string $custCode
*/
$getBriva = $bri->getBriva('77777', '123456789115')->toJson();
```

### Update BRIVA

Update existing BRIVA account.

```php
/*
* @param array
*/
$updateBriva = $bri->updateBriva([
    'brivaNo' => '77777',
    'custCode' => '123456789115',
    'nama' => 'Brigita',
    'amount' => '1000000',
    'keterangan' => "BRIVA Testing",
    'expiredDate' => "2020-03-10 23:59:00",
])->toJson();
```

### Delete BRIVA

```php
/*
* @param string $briva_no
* @param string $cust_code
*/
$deleteBriva = $bri->deleteBriva('77777', '123456789115')->toJson();
```

### Get Status

Get payment status of an existing BRIVA account.

```php
/*
* @param string $brivaNo
* @param string $custCode
*/
$getStatusBriva = $bri->getStatusBriva('77777', '123456789001')->toJson();
```

### Update Status
Manage payment status of an existing BRIVA account

```php
/*
* @param array
* @param string $statusBayar Y|N
*/
$updateStatusBriva = $bri->updateStatusBriva([
    'brivaNo' => '77777',
    'custCode' => '123456789001',
    'statusBayar' => 'Y',
])->toJson();
```

### Get Report
Get transaction history of all BRIVA accounts registered to your BRIVA number.

```php
/*
* @param string $brivaNo
* @param string $startDate FORMAT (Ymd)
* @param string $endDate FORMAT (Ymd)
*/
$getReportBriva = $bri->getReportBriva('77777', '20200227', '20200227')->toJson();
```

### Get Report Time
Get a registered BRIVA account transaction history based on the time of your BRIVA number.

```php
/*
* @param string $brivaNo
* @param string $startDate FORMAT (Y-m-d)
* @param string $startTime FORMAT (H:i)
* @param string $endDate FORMAT (Y-m-d)
* @param string $endTime FORMAT (H:i)
*/
$getReportTimeBriva = $bri->getReportTimeBriva('77777', '2019-05-10', '10:30', '2019-05-10', '12:30')->toJson();
```