The DatabaseHelper class is used to access a mysql database, and uses the PDO class to connect and perform database operations. If you are using the `APIHelper` Class the default DatabaseHelper is pre-configured and is accessible as a private class member, use ```self::$db``` to access it.

## Setup

### Create a new DatabaseHelper Instance  

```php
$dataHelper = new DatabaseHelper($url, $username, $password, $database);
```

### Connecting To The Database

Will either return a db connection or false.

```php
if($db = connect()) {
  // use $db
}
```

### Get the current DB Connection

```php
if($db = $dataHelper->getDB()) {
  // use $db
}
```

## Query The Dataabase

Plain query.  

```php
try {
    $dataHelper->query($queryString);
} catch (Exception $e) {
    // handle error
}
```

Get query result

```php
try {
    $result = $dataHelper->query("SELECT * FROM users");
    
    $result = $result->fetch();
    echo $result['id']; 
} catch (Exception $e) {
    echo $e->getMessage();
}
```

### Query With Parameters

to prevent SQL injections, use the parameters array to pass parameters to the query.

```php
try {
    $result = $dataHelper->query("SELECT * FROM users WHERE id=:id", array(':id'=>1);
    $result = $result->fetch();
    echo $result['id'];
} catch (Exception $e) {
    // handle error
}
```

If the Error Logging is enabled in your `configs.json` file
then error logging will work automatically. 

### Finding one row of data

To find a single row of data use the 'find' method.  This method will throw an exception if the item is not found, pass 'false' as the last parameter if you do not wish an exception to be thrown.

```php
try {
    if($dataHelper->find('*',array('id' => $id), $tableName, 'Not found message')) {
        echo 'Item exists';
    } else {
        echo 'Item does not exist';
    }
} catch (Exception $e) {
    echo $e->getMessage();
}
```

## Transactions

### Start a transaction:

```php
$dataHelper->beginTransaction();
```

### Rollback a transcation:

```php
$dataHelper->rollback();
```

### Commit a transaction:

```php
$dataHelper->commit();
```

### Transactional Query

If a transaction is started and a query fails, the 'DataabseHelper' class with perform a rollback automatically.

```php
try {
    $dataHelper->beginTransaction();
    $users = $dataHelper->query("SELECT id FROM users");
     
    while($user = $users->fetch()) {
        if($dataHelper->query("DELETE FROM useres WHERE id=:id", array(':id'=>$user['id']))) {
            if($dataHelper->commit()) {
                echo 'Query Successful';
            }
        }    
    }
} catch (Exception $e) {
    echo $e->getMessage();
}
```

### Pagination

When fetching data from a table filtering is sometimes not enough, pagination is used to limit your result set to reduce bandwidth and data size as well as to select a set range of data.  This is used in pagination and when you need to get records that may not be in order.

If you do not to filter by and explicit ID and or a range of data then use the mysql ```offset``` function for pagination functionality.

https://dev.mysql.com/doc/refman/8.0/en/select.html

A good [example](https://www.tutorialspoint.com/pagination-using-mysql-limit-offset) of database pagination.

### Manual Pagination

**USE AT OWN RISK**

While not officially deprecated this method may go away in the future, you should make use of ```offset``` and ```limit``` in your queries for better pagination however custom filtering may be required.

**Parameters**

* $tableName - The name of the table that will be paginated (Required)
* $id - The name of the column that will be tracked for pagination (Required)
* $sinceID - The min id value to get, this variable is **optional**
* $maxID - The max id value to get, this variable is **optional**
* $deleted - Deleted option, can b custom according to application needs, this variable is **optional**
* $limit - Fetch limit, default is 40 max limit is 1000, this variable is **optional**
* $order - MySQL order option, desc, asc, etc... this variable is **optional**

```php
$dataHelper->getOffsetRange($tableName, 'id', $sinceID, $maxID, $deleted, $limit, $order);
```

This function will return an array with the built query and the parameters for the PDO query.

- ```$pagination['query']``` will return the query string, legacy access is ```$pagination[0]```
- ```$pagination['params']``` will give you the parameters to substitute in the query.  legacy access is ```$pagination[1]```

Example:

```php
$pagination = $dataHelper->getOffset('users', 'id', 56, 0, '', 40, 'DESC');

$myQuery = "SELECT * FROM users WHERE ".$pagination['query'];

// it's best to do this in a try/catch block
$results = $dataHelper->query($myQuery, $pagination['params']));

// Do something with results...
```

If you leave all optional variables blank the returned data set will be the 40 most recent rows in the table.

## Query Filtering

2 methods are needed for query filtering, one to build the query string and another for the parameter substitutions.

### Query Filter String

Supported conditions are **AND** and **OR**, these are globally applied to the query.

The ```$filters``` parameter are in the form of a key value array with the keys being valid table columns.

```php
$db->buildFilterQueryString($filters, $condition)
```
 
### Query Filter Parameters

Once again the filters are in the form of a key value array with the keys being valid table columns.

```php
$db->buildFilterQueryParameters($filters);
```

### Query Filter Example

```php
$filters = array('id'=>1,'another_col_name'=>'some value');

$queryString = "SELECT * FROM table_name WHERE";
$params = array(); // query params

$queryStringFilter .= $db->buildFilterQueryString($filters, 'AND'); // the last parameter 'AND' is optional as AND is the default.

$filterParams = $db->buildFilterQueryParameters($filters); 
$params = array_merge($params, $filterParams); // a merge is only required if the original params array has values.

// do query operation here

```

### Partial Response

When a partial responses is needed all you have to do is pass in the string with the fields from your request.  These fields directly relate to fields in the database, if you would like them to be different then you must validate them before sending them with a query.  The parsePartialResponse function will return an array, sometimes multidimensional depending on if you have nested data.  

To access the root fields of a parsed partial response string, access them at the '0' index.

```php
$fields = 'id,name,age,email';

$dataHelper->parsePartialResponse($fields);
```

## Nested Data 

Some objects fetched from the database may contain nested data objects, such as retrieving logs for a user as well as the user info.  If you wanted to specify what user info to get as well as what log info to get all you have to do is use '.' syntax on the log object, the root object will never use dot syntax.

Example

```php
$fields = 'id,name,age,email,logs.ip,logs.date';
```

To access them after parsing, the array key is the common object, in this case "logs".

```php

// will return array of fields for 'logs' object
print_r($parsedFields['logs']);

```