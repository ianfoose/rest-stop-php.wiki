The APIHelper Class does most of the heavy lifting for the API, it gives an interface to included utilities and the database.

### Included Classes:

These classes are included but not used unless manually loaded, the only exception is the DataHelper Class, it's loaded and configured but not used until called.

* DatabaseHelper
* ErrorLogger
* EmailServices
* IPServices
* NotificationServices
* TokenServices 

## Use

In most cases your custom class will want to inherit from this class, however if you want to manually construct this class for use you can, there is an optional argument for your API configuration file, if it' in the default location then you do not need to pass in an absolute path.

Inherit

with inheritance you can call all class methods by using `$this` as the prefix.

```php
class myClass extends APIHelper {
    // TODO: build class
}
```

Manually:

```php
$apiHelper = new APIHelper($customConfigPath);
```

This class will automatically set up some environment variables if they are specified in your `config.json`, these variables are,

* Timezone
* Environment
* Error Logging
* Database Tables names

For more info see [Config File](https://github.com/ianfoose/php-rest-api/wiki/Config) for all available properties and acceptable values.

The only publicly accessible variables are:

* `$db` the pre configured [DatabaseHelper](https://github.com/ianfoose/php-rest-api/wiki/Database-Helper) Class, accessible at ```self::$db```
* `$configs` your API [configs](https://github.com/ianfoose/php-rest-api/wiki/Config)
* `$tables` your database table names, specified by you, **NOTE:** if you do not specify any table names the required names will be automatically inserted for you.

## Utilities

Contains formatting utilities for different data types.  

### Data Integrity

You can check if necessary data exists with this helper function.  The ```checkIfDataExists``` function takes a key/value array of non-optional data to check for, it checks if the data has a value, if not an exception is thrown with a message stating what is missing. 
 
```php
try {
    $apiHelper->checkIfDataExists(array('name'=>@$_GET['name']));
} catch (Exception $e) {
    // handle error
}
```

### Dates

Used for formating a date. 

```php
$stringDate = $apiHelper->formatDate($date);
```

A format can be passed as the second parameter for manual formating of the date.  

```php
$stringDate = $apiHelper->formatDate($date, 'Y-m-d');
```

### File Size

The last parameter, 'suffix' is used for putting a readable suffix on, such as 'mb' or 'GB'.  

```php
$size = $apiHelper->formatSize($bytes, true);
```

### Bools

A string representing a bool from an int.

```php
$bool = $apiHelper->getStringBoolFromInt(1);
```

A string value from a boolean.  

```php
$bool = $apiHelper->getStringBoolFromBool(true);
```

A boolean value from an int.  

```php
$bool = $apiHelper->getBoolFromInt(1); 
```

A bool from a string.  

```php
$bool = $apiHelper->getBoolFromString('true');
```

An int value for a bool.  

```php
$bool = $apiHelper->getIntFromBool(true);
```