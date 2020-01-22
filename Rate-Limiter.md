Rate Limiting you API is a good practice and not serves to protect but also preserve resources and bandwidth.  While you can extend the built-in rate limiting functionality by providing your own rate limiting handler for routes, the framework offers a built-in PHP session based limiter that limits based upon a clients IP.
 
## Rate Limit by IP

