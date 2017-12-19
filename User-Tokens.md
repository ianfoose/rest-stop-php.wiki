## User Tokens

Located under 'api_utilities' the 'TokenServices' class provides a means for generation, retrevial and validation of tokens/refresh tokens.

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

This method returns an array with a new token and refresh token if all conditions are met.

```php
try {
  $tokenSet = $tokenServices::refreshToken($token);
  
  echo $tokenSet['token']; // new token
  echo $tokenSet['refresh_token']; // new refresh token
} catch(Exception $e) { // error
  echo $e->getMessage();
}
```