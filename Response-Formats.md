The only supported formats at the moment are JSON, XML and text, you can set a default format in your [Config File](https://github.com/ianfoose/php-rest-api/wiki/Config#response-format)

### Supported

* JSON
* XML
* Text
* CSV 

### CSV Limitations

When using the **CSV** response format it's important to note that multi-dimensional arrays/objects will not export as expected due to flat nature of a **CSV** file.  

### Setup

To specify an output type, include it in your header by setting the content  
type.  

Example: ```'Content-Type':'application/json'```

or

Specify the output type by including it in the URL.  

Example: ```https://api.yourdomain.com/v1/someresource.json```