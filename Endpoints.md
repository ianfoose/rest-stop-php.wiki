Endpoints are the core of the API since they expose functionality to requests and relay data to handlers to store in a database.  

## Construct Endpoints

## Secure Endpoints

Securing API endpoints is key to keeping your API safe from multiple forms of attacks and secure from unauthorized access.

Before you secure an endpoint you will need to create an [Auth Handler]() and link it to an Endpoint.

To secure an endpoint, add a handler when constructing it.  If you pass `true` as the auth handler it will automatically use the default handler, if no default handler exists it will fail and prevent access to the endpoint.  You can also use a named handler such as `posts` or `secure` instead of `true`.

```php
Router::get('/test', function($req, $res) {
    $res->output('This is a secured endpoint');
}, true);
``` 