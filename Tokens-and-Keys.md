Located under 'api_utilities' the 'TokenServices' class provides a means for generation, retrieval and validation of tokens and API keys.

This class provides a mechanism for API Keys and Tokens, the differences and use cases are described below.

### API Tokens

An API Token is typically unique for each user and sometimes may be associated with a refresh token, this acts as an Authentication mechanism.  An API Token should be treated as private since it's used to restrict access to API resources, it should be sent in the request headers for maximum security.

### API Keys

An API Key is used for "entry" purposes only and should not grant access to any API resources.  This key should be long lived and may have an expiration date attached.  API Keys can be easily revoked however this may render a client application useless, these keys should also be sent in the request header however they may be sent in the URL or the body.  API Keys are considered public and not as secure as an API Token.

An example of API Key usage is to grant a mobile application API access, without the key the API would return a ```403``` response for all requests.  With an API key the API would be accessible to the mobile application
### Setup

Before use set a custom 'prefix' and 'secret' value for the tokens in ```Constants.php```.

```php
const TOKEN_SECRET  = 'your_secret';
const PREFIX = 'your_prefix';
```

BE VERY CAREFUL IN THE STORAGE OF THE 'SECRET'!!

one-legged tokens are can be generated for users of the api.

### Generate A Token

```$data``` is an array of user-defined data to be included with the token.

```php
$token = TokenServices::createToken($id, $data);
```

### Validate A Token

```php
if(TokenServices::validate($token)) {
  echo 'valid';
} else {
  echo 'invalid';
}
```

### Generate A Refresh Token

This method takes a parameter of ```$id``` which is a unique ID for a user and an optional  
parameter of ```$data``` for any user-defined body data.

```php
try {
  $refreshToken = $tokenServices->createRefreshToken($id, $data);
} catch(Exception $e) {
  echo 'Error '.$e->getMessage();
}
```

### Validate A Refresh Token

This method must be called with an instance of the 'TokenServices' class.

```php
if($tokenServices->validateRefreshToken($token)) {
  echo 'valid';
} else {
  echo 'invalid';  
}
```

### Refresh A Token

This method must be called with an instance of the 'TokenServices' class.

This method returns an array with a new token and refresh token if all conditions are met.  The following parameters are optional, the second parameter is the new tokens expiration time, this will default to 5 minutes from creation, the next optional parameter is to regenerate the refresh token used to invalidate it, if set to true you may provide the last optional parameter which specifies the new refresh token's expiration time which defaults to 1 hour from regeneration.

```php
try {
  $tokenSet = $tokenServices->refreshToken($token, '+5 Minutes', true, '+1 Hour');
  
  echo $tokenSet['token']; // new token
  echo $tokenSet['refresh_token']; // new refresh token
} catch(Exception $e) { // error
  echo $e->getMessage();
}
```