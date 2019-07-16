Endpoints are the core of the API since they expose functionality to requests and relay data to handlers to store in a database.  You may put them in any class in any file but that class must inherit from `APIHelper.php` and be included and initiated in `api.php` before running the API.  

## Construct Endpoints

To build an endpoint you will need to put it in the `api.php` file or in a class file that will be exposed in `api.php`.  The endpoint must go in the classes constructor method.

```php
Router::get('/data', function($req, $res) {
    $res->output('Data Endpoint');
});
```

In some cases you may need to override another endpoint, possibly from one of our utility classes such as ```EmailServices.php``` to extend functionality.  To do this pass `true` as the fourth parameter after the `Auth Handler` variable.

```php
Router::get('/data', function($req, $res) {
    $res->output('Override Data Endpoint');
}, false, true);
```

## Secure Endpoints

Securing API endpoints is key to keeping your API safe from multiple forms of attacks and secure from unauthorized access.

Before you secure an endpoint you will need to create an [Auth Handler](https://github.com/ianfoose/php-rest-api/wiki/API-File#auth-handlers) and link it to an Endpoint.

To secure an endpoint, add a handler when constructing it.  If you pass `true` as the auth handler it will automatically use the default handler, if no default handler exists it will fail and prevent access to the endpoint.  You can also use a named handler such as `posts` or `secure` instead of `true`.

```php
Router::get('/test', function($req, $res) {
    $res->output('This is a secured endpoint');
}, true);
``` 