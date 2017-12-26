To use error logging, be sure to set the conection information  
in ```Constants.php```.

The class ```DatabaseHelper``` automatically uses this class to log  
errors if the correct constants and database are setup.

## Setup

To build your database for error logging, first create a database or use an existing one.  
Then run the provided script, ```error_log.sql```, to create the table for error logging.

## Use

All methods are called statically and throw exceptions on error.

### Log an error

The first parameter is the ```Code```, this can be an HTTP  
Status code or a custom error code.

The second parameter is the ```Description```, this is what went  
wrong and can be technical in nature.

The third and last parameter is the ```Message```, this is usually  
a user facing error message, but can be technical. 

```php
try {
    ErrorLogger::logError(500,"An invalid SSL certificate was detected.","A network error occurred.");
} catch(Exception $ex) {
    echo 'An error occurred';
}
```

### Search Error

```php

```

### Get Number of Errors

```php

```

### Get Errors

```php

```php

### Get an Error

```php

```

### Delete an Error

The only parameter is the ```$errorID```.

```php
try {
    ErrorLogger::deleteError(12345);
} catch(Exception $ex) {
    echo 'An error occurred';
}
```