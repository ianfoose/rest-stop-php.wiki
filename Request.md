# Request

The Request object holds all the information received from the client.  This object is usually passed to your endpoint helper from the API Handler in the `$req` object.  

This object is readonly.

### Request Properties

* ```$endpoint``` - The current endpoint
* ```$params``` - The parameters in the endpoint.
* ```$body``` - The body data in the request sent from the client.
* ```$headers``` - Request headers
* ```$token``` - A decoded token object if a token header is present.
* ```$format``` - A string with the format that the data should be returned in, ex json or xml.