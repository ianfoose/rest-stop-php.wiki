This file is where all the magic happens.  It is recommended that you use this file as an entry point for your API as using a custom one will require manual configuration changes.  If you must use a custom file you can include it and initiate the class to be available as an extension of the API.

Configuration of this file is important and unintended changes or modifications to some parts of the code or inheritance may throw errors.  

The api.php file consists of a main class ```API``` which inherits from the ```APIHelper``` class.  

The ```APIHelper``` class takes care of all the processing and setup.

Include all of your other class files here that contain routes for the API.

Construct the parent class.

```parent::__construct(); ```

Put any other endpoints in the constructor method of the class or in another class and or file which will be included here.  For more information on endpoints, see the [Endpoints](https://github.com/ianfoose/php-rest-api/wiki/Endpoints) guide.

## Auth Handlers

In order to ensure that your API is secure it's important to lock down your endpoints to be used only by authenticated parties.  If some endpoints are public you can implement other rate limiting methods such as IP based restrictions.

In the framework we have a system of "Auth Handlers" that handle authentication for subscribed endpoints, an endpoint can only be subscribe to one Auth Handler at a time, but multiple handlers can have the same Auth Handler.

The default Auth Handler, known as `default`, denies all requests for security, return `true` to allow api access, but the better solution is to deploy some sort of rate limiting or access control. 

```php
$this->addAuthHandler('default', function($req, $res) {
    // TODO: put token handling or other auth handling here
    return false; 
});
```
In some cases you will need the same Authentication Handler for multiple endpoint types, to do this, pass an array of Authentication Handler names instead of a single string.

```php
$this->addAuthHandler(array('default', 'posts'), function($req, $res) {
    // TODO: put token handling or other auth handling here
    return false; 
});
```

## Rate Limit Handler

To use rate limiting with our API we make use of Rate Limit Handlers for endpoints, here we can specify a 'default' handler and provide a [Rate Limiter Configuration](https://github.com/ianfoose/rest-stop-php/wiki/Config#rate-limiting).

```php
$this->addRateLimitHandler(array('default'), function($req, $res) {
    $rateLimiter = new RateLimiter();
    return $rateLimiter->rateLimitByIP();
});
```

In some cases you will need the same Rate Limit Handler for multiple endpoint types, to do this, pass an array of Rate Limit Handler names instead of a single string.

```php
$this->addRateLimitHandler(array('default', 'posts'), function($req, $res) {
    $rateLimiter = new RateLimiter();
    return $rateLimiter->rateLimitByIP();
});
```

**Note:**  Most of our included modules have an optional `exposeAPI` method which will create the API endpoints for you so you don't have to unless you need to override them.  Those Auth Handler names can be found in each respective utility class documentation under the API section. 

To secure your endpoint(s) refer to [Endpoint Security](https://github.com/ianfoose/php-rest-api/wiki/Endpoints#secure-endpoints) To secure an endpoint, add a handler when constructing it.  If you pass `true` as the auth handler it will automatically use the default handler, if no default handler exists it will fail and prevent access to the endpoint.  You can also use a named handler such as `posts` or `secure` instead of `true`.

## Finally

Finally...  Run the API!

Make sure that any included class or files are done so before running the API.

Including Classes
```php
include('MyAPIClass.php');

...

// outside constructor, before running API
new MyAPIClass();

```

This should be at the bottom of the file.

```php
$api = new API();
$api->run();
```

## Troubleshooting

If you are having trouble accessing the API it could be for a few reasons, ensure that your root directory and API directory has correct permissions for the WebServer to host it.  Also ensure that the [URL Rewriting](https://github.com/ianfoose/php-rest-api/wiki/Install#url-rewriting) is working correctly.

Another problem could be that your [Config File](https://github.com/ianfoose/php-rest-api/wiki/Config) is not properly setup.  Certain fields such as database and environment need to be set correctly for the API to function.

If you are running into an issue where you cannot load the API and you have changed the name of the root directory from `api`, then you will need to set the `base_url` key in the [Config File](https://github.com/ianfoose/php-rest-api/wiki/Config#base-url) for the API to properly process requests.

Refer to the [Install Guide](https://github.com/ianfoose/php-rest-api/wiki/Install) for more  assistance.