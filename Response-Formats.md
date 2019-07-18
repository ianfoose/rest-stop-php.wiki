The only supported formats at the moment are JSON, XML and text, you can set a default format in your [Config File](https://github.com/ianfoose/php-rest-api/wiki/Config#response-format)

### Supported

* JSON
* XML
* Text
* CSV **(Coming Soon)**

### Setup

To specify an output type, include it in your header by setting the content  
type.  

Example: ```'Content-Type':'application/json'```

or

Specify the output type by including it in the URL.  

Example: ```https://api.yourdomain.com/v1/someresource.json```