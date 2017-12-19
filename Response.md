## API Response

The API Response class is used mainly to return custom responses  
consiting of a status code other than 200 and or a non standard payload.  
The response object also allows you to send back data as well as a  
manual response code.

### Response Code

When setting a standard HTTP Response code, no error message is  
needed if you don't want to override the default message.

```php
  $response = new Response(304);
```

### Response and Data

```php
$response = new Response(200,$someData);
```