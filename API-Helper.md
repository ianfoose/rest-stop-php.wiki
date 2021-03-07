The APIHelper Class does most of the heavy lifting for the API, it gives an interface to included utilities and the database.

**NOTE:** The DataHelper Class, is loaded and configured but not used until called.

## Use

In most cases your custom class will want to inherit from this class, however if you want to manually construct this class for use you can, there is an optional argument for your API configuration file, if it' in the default location then you do not need to pass in an absolute path.

### Inherit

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

### Pagination Methods

### Query String Values

To avoid PHP warning and or errors it's important to check for and validate a parameter's and its value.

**Parameters**

* Parent Array - $_GET, $_POST etc...
* Key - The key for the data in the parent array.
* Default  - A default value if the key is empty or not found in the parent array. **Optional**

```php
$apiHelper->getQueryValue($_GET, 'name', 'John Smith');
```	
	
### Offset

The offset is used for paging database rows, the default is 0.

```php
$apiHelper->getQueryOffset();
```	
	
### Limit

The limit parameter is used for limiting the number of database rows returned, the default is 40 unless specified in your [config.json](https://github.com/ianfoose/rest-stop-php/wiki/Config#database)

```php
$apiHelper->getQueryLimit()
```	
	
### Direction

A direction to retrieve database rows, either **ASC** or **DESC**, the default is **ASC** unless specified in your [config.json](https://github.com/ianfoose/rest-stop-php/wiki/Config#database)

```php
$apiHelper->getQueryDirection()
```		

### Data Integrity

You can check if necessary data exists with this helper function.  The ```checkIfDataExists``` function takes a key/value array of non-optional data to check for, it checks if the data has a value, if not an exception is thrown with a message stating what is missing. 
 
```php
try {
    $apiHelper->checkIfDataExists(array('name'=>@$_GET['name']));
} catch (Exception $e) {
    // handle error
}
```

## Database Activity

When storing and updating data it's important to keep track of changes and status updates.  While it's up to you build a database schema that best supports this we have built a few functions to make this easier.  Typically when storing changes you will have a separate table that mirrors the table to track changes on.  This part is simple however there may be many different reasons, or events, that trigger data to be written to the edit table.  For that we have created an `activity` table that stores `logs` of changes and the affected objects along with other info such as what triggered the change and the date and time stamp. 

### Save a Activity
**Parameters:**

* $objectID - The object being editing.
* $rowID - The new row, activity, associated with the ObjectID row (Optional).
* $objectType - The type of object being edited.
* $editingID - The row editing the object,
* $event - The name of the activity, default 'changed'.

```php
$apiHelper->saveActivity($objectID, $objectType, $editingID, $event);
```

### Get Single Activity Log

```php
$activity = $apiHelper->getActivityLog($activityID);
```


### Get Activity Count

You can use the **strict** flag to only match filter values, if not set or set to **false** data including all filter values will be returned. 

```php
$activityCount = $apiHelper->getActivityCount($filters, strict);
```

### Get Activity Logs

You can use the **strict** flag to only match filter values, if not set or set to **false** data including all filter values will be returned. 

```php
$activity = getActivity($filters, $strict, $direction, $offset, $limit);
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