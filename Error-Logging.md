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

### Search Errors

The only parameter is the query string.

```php
try {
    ErrorLogger::searchErrors('400 Error');
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Get Total Number of Errors

The only parameter is optional is the  
deleted filter.  '1' for deleted, '0' for  
active and empty for everything.

```php
try {
    ErrorLogger::getNumberOfErrors();
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Get Errors

All parameters are optional,

The first is the sinceID, the starting ID,  
The second id the maxID, the maxmimun ID to  
fetch, the third is the limit, how many results,  
and the last is the deleted filter.

```php
try {
    $errors = ErrorLogger::getErrors();
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Get an Error

The only parameter is the error ID.

```php
try {
    ErrorLogger::getError(783473);
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Delete an Error

The only parameter is the ```$errorID```.

```php
try {
    ErrorLogger::deleteError(12345);
} catch(Exception $ex) {
    echo $e->getMessage();
}
```