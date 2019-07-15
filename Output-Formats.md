# Supported Output Formats  

The only supported formats at the moment are JSON and XML, you can set a default format in your [Config File](https://github.com/ianfoose/php-rest-api/wiki/Config)

To specify an output type, include it in your header by setting the content  
type.  

Example: ```'Content-Type':'application/json'```

or

Specify the output type by including it in the URL.  

Example: ```https://api.yourdomain.com/v1/someresource.json```