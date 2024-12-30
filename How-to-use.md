## Step 1 - Errors returns


```php
<?php
use CMW\Controller\OverApi\OverApi;
OverApi::returnError(RequestsErrorsTypes::NOT_FOUND, ['unable to find user']);
?>
```

List of `RequestsErrorsTypes` is available [here](https://github.com/Overheat-Studio-Community/cmw-package-overapi/blob/main/Type/RequestsErrorsTypes.php)

**After calling the returnError() method, the process is finished.**

## Step 2 - Requests returns

```php
use CMW\Controller\OverApi\OverApi;
OverApi::returnData(['message' => 'Payment completed', 'item' => $item->getName()]);
```

If returnData() body is empty a 204 is returned, instead a 200 is provided.

**After calling the returnData() method, the process is finished.**