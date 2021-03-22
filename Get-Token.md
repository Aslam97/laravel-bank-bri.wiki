Generates a token that must be included with every API call. Put this token in the `Authorization` attribute in the Header.

### Facades

```php
use BriAPI;

$getToken = BriAPI::getToken()->toJson();

$getToken['access_token'];
$getToken['expires_in'];
```

### Helper

```php
$accessToken = briapi()->getToken()->toJson();
```

Instead of requesting `access_token` everytime you make an API call. you should put the access token (first time you generate token) in your database. later you can check if token exists and not expired. then use token from database