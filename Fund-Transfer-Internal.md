## Account Validation

Do this before call api `transfer` to validate `sourceAccount (rekening sumber)` and `beneficiaryaccount (rekening tujuan)`

### **Note***
> if `sourceAccount` or `beneficiaryaccount` is less than 15 add `0` in front of it. Example: 020601000003301 (ALREADY HANDLE IN THIS PACKAGE)

```php
/**
 * Fund transfer internal account validation
 *
 * @param string $sourceAccount
 * @param string $beneficiaryAccount
*/
$accountValidation = $bri->FTIAccountValidation('888801000003301', '888801000157508')->toJson();
```

## Transfer

used to make requests to transfer funds between two BRI accounts. There is a total transaction limit and daily transaction limit that will be set by BRI.

FeeType
1. OUR (Fee charged to sender (default))
2. BEN (The fee is charged to the recipient)
3. SHA|1000 (The fee is shared between sender and recipient, with the sender charged Rp. 1000 and the recipient charged the remainder)

```php
/**
 * Fund transfer internal
 *
 * @param array $data
*/
$transfer = $bri->FTITransfer([
    'noReferral' => '20210212002', // unique number max: 20
    'sourceAccount' => '888801000157508', // Rekening sumber
    'beneficiaryAccount' => '888801000003301', // Rekening tujuan
    'amount' => '1000.00', // Nominal transfer Format ##.##
    'feeType' => 'OUR', // OUR | BEN | SHA | 1000
    'transactionDateTime' => '14-02-2000 19:30:10', // Tanggal dan waktu transaksi, format: dd-MM-yyyy HH:mm:ss
    'remark' => 'Disburse 20201918',
])->toJson();
```

## Check Status

```php
/**
 * Fund transfer internal
 * Check transaction status
 *
 * @param string $noReferral
*/
$checkStatus = $bri->FTICheckStatus('20210212002')->toJson();
```