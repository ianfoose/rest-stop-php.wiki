Rate Limiting you API is a good practice and not serves to protect but also preserve resources and bandwidth.  While you can extend the built-in rate limiting functionality by providing your own rate limiting handler for routes, the framework offers a built-in PHP session based limiter that limits based upon a clients IP.  See the [Rate Limiter](https://github.com/ianfoose/rest-stop-php/wiki/Config#rate-limiting) section in the [config.json](https://github.com/ianfoose/rest-stop-php/wiki/Config) file for more configuration information.
 
## Rate Limit by IP
The primary rate limiting function is ```rateLimitByIP()``` and uses the PHP session engine to cache limits.

** Parameters: **

The following parameters may be priovided to the method but they can also be configured in the [config.json](https://github.com/ianfoose/rest-stop-php/wiki/Config#rate-limiting) file, this method is preferred as the values are globally applied.

* $max_requests - The maximum amount of API request for the given interval.
* $interval - The maximum amount of time that the maximum amount of requests may take place.

```php
$limiter->rateLimitByIP(100, 60);
```

## Auto Enforce

By setting "auto_enforce" to "true" in your [config.json](https://github.com/ianfoose/rest-stop-php/wiki/Config) file, you can apply your default rate limiter handler without modifying your route constructors.  

** Note:**  If you need to add a named handler you will need to modify the affected route constructors.