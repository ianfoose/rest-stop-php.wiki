This file is where all the magic happens.  

Configuration of this file is important and unintended changes or modifcations to some parts of the code or inheritance may throw errors.  

The api.php file consists of a main class ```API``` which inherits from the ```APIHelper``` class.  

The ```APIHelper``` class takes care of all the processing and setup.

Include all of your other class files here that contain routes for the API.

Construct the parent class.

```parent::__construct(); ```

Also be sure to set the desired timezone, this is important for proper time formating.  
By default it's set to UTC.



Put any other routes in the constructor method of the class.

A general catch all route for blank routes.

```php
Router::all('/',function() {
  return 'My API';
});
```

## Auth Handlers

In order to ensure that your API is secure it's important to lock down your endpoints to be used only by authenticated parties.  If some endpoints are public you can implement other rate limiting methods such as IP based restrictions.

In the framework we have a system of "Auth Handlers" that handle authentication for subscribed endpoints, an endpoint can only be subscribe to one auth handler at a time, but multiple handlers can have the same auth function.

The default auth handler that allows all request through, it is known as 'default'.
```php
$this->addAuthHandler('default', function($req, $res) {
    // TODO: put token handling or other auth handling here
    return true;
});
```
To secure your endpoint(s) refer to [Endpoint Security](To secure an endpoint, add a handler when constructing it.  If you pass `true` as the auth handler it will automatically use the default handler, if no default handler exists it will fail and prevent access to the endpoint.  You can also use a named handler such as `posts` or `secure` instead of `true`.

```php
Router::get('/test', function($req, $res) {
    $res->output('This is a secured endpoint');
}, true);
``` ) on the endpoints page.

## Finally

Finally...  Run the API!

```php
$api = new API();
$api->run();
```

## Troubleshooting

If you are having trouble accessing the API it could be for a few reasons, ensure that your root directory and API directory has correct permissions for the WebServer to host it.  Also ensure that the [URL Rewriting](https://github.com/ianfoose/php-rest-api/wiki/Install#url-rewriting) is working correctly.

Another problem could be that your [Config File](https://github.com/ianfoose/php-rest-api/wiki/Config) is not properly setup.  Certain fields such as database and environment need to be set correctly for the API to function.

If you are running into an issue where you cannot load the API and you have changed the name of the root directory from `api`, then you will need to set the `base_url` key in the [Config File](https://github.com/ianfoose/php-rest-api/wiki/Config#base-url) for the API to properly process requests.

Refer to the [Install Guide](https://github.com/ianfoose/php-rest-api/wiki/Install) for more  assistance.