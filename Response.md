A Response object is used to send a response to the client, you can send data, headers and response codes back to the client.

### Response Class

When manually creating a response class it's important to send the desired response format for the response body, it will default to your [config](https://github.com/ianfoose/php-rest-api/wiki/Config#response-format) if left blank, supported response formats can be found [here](https://github.com/ianfoose/php-rest-api/wiki/Response-Formats#supported)  

```php
$res = new Response('json');
```

Otherwise if sending a response from an endpoint, it's typically pre-constructed and all you have to do is set the data and an optional response code.  To do this you call the `output` function on the object and it will do the rest.

```php
$res->output('This is some data', 200);
```

If the response code is left blank it will default to `200`, also if you provide any data that is not an array the default key name that will be set is `result` unless your format is set to `text`.

### HTTP Status Codes

The response class will automatically map an HTTP Status Code with the appropriate HTTP Response message, if you would like to customize the response messages all you have to do is set them in your [config file](https://github.com/ianfoose/php-rest-api/wiki/Config#http-status-codes).