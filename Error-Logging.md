**Deprecated**  It's encouraged to use PHP's builtin ```error_log``` method to record errors, this is the more efficient method an is now used throughout the Rest-Stop framework.  This [module](https://github.com/ianfoose/rest-stop-php/wiki/Modules) will soon be removed from the framework and although it can be manually added and used, we strongly encourage you to defer to the PHP built-in method.

## Setup

To automatically use error logging, be sure to set database connection information  
in your [config file](https://github.com/ianfoose/php-rest-api/wiki/Config#database) and set [error logging]() to "true".

NOTE: Error logging is disabled by default in "development" but it can be overridden by setting your environment to log errors in development, more on that in the [config file](https://github.com/ianfoose/php-rest-api/wiki/Config).

The class ```DatabaseHelper``` automatically uses this class to log  
errors if the correct configs are setup.

## Use

All database errors are logged automatically if using the ```DatabaseHelper``` Class but you can use this class to log other error types as well.

To use manually you must create an instance of the class.

```php
$ErrorLogger = new ErrorLogger();
```

### API Endpoints

To use this class unmodified in your API you can simply create a new instance in your `api.php` file and pass `true` in the constructor and it will now be available to your API.

```php
try {
    new ErrorLogger(true);
} catch ($e) {
    // handle error
}
```

### Endpoints:

* ```GET /errors``` **Parameters:** offset, limit, deleted
* ```GET /error/:id``` **Paramters:** Id
* ```GET /errors/count/number``` **Parameters:** deleted
* ```GET /errors/search/:query``` **Paramters:** offset
* ```DELETE /error/:id``` **Paramters:** Id

## Functions

### Log an error
This method logs an error

Parameters:

* ```$code``` if the error code, this can be an HTTP Status code or a custom error code.
* ```$description``` this is what went wrong and can be technical in nature.
* ```$message``` this is usually a user facing error message, but can be technical.

```php
try {
    $ErrorLogger->logError(500,"An invalid SSL certificate was detected.","A network error occurred.");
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

The only parameter is optional is the deleted filter.  '1' for deleted, '0' for active and empty for everything.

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

Deletes an error, this performs a soft delete only.  **(Coming Soon: Hard Deletes)**

The only parameter is the ```$errorID```.

```php
try {
    $ErrorLogger->deleteError(12345);
} catch(Exception $e) {
    echo $e->getMessage();
}
```