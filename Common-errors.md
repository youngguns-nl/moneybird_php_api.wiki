# Common errors

## Http status 0 returned

If you get an unknown http status 0 error, there might be something wrong with your SSL config. You can test this by adding the following line before doing a request:
```php
<?php
Moneybird\HttpClient::$verifyHostAndPeer = false;
?>
```
If this solves your problem, please check the SSL config on the server. Do not use this code on production!
[Download](http://curl.haxx.se/docs/caextract.html) updated certificates and follow the instructions on the website. Use the following code when calling HttpClient:
```php
<?php
$transport = new Moneybird\HttpClient(array(CURLOPT_CAINFO, '/path/to/ca-bundle.pem'));
?>
```
