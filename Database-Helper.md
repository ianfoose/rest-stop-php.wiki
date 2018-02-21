The DatabaseHelper class is used to access a mysql database, and uses the PDO class to connect and perform databse operations. 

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

### Query The Dataabse

Plain query.  

```php
$dataHelper->query($queryString);
```

Get query result

```php
if($result = $dataHelper->query("SELECT * FROM users")) {
  $result = $result->fetch();
  echo $result['id'];
} else { // error
  echo 'Code: '.$dataHelper->errorCode.' '.$dataHelper->errorMessage;
}
```

### Query With Parameters

to prevent SQL injections, use the parameters array to pass parameters to the query.

```php
if($result = $dataHelper->query("SELECT * FROM users WHERE id=:id",array(':id'=>1)) {
  $result = $result->fetch();
  echo $result['id'];
} else { // error
  echo 'Code: '.$dataHelper->errorCode.' '.$dataHelper->errorMessage;
}
```

### Error Handling

To access error data, use the ```errorCode``` property for the associated HTTP status code for the error and  
the ```errorMessage``` for a an description.  

```php
if($result = $dataHelper->query($queryString,$params)) {
  $result->fetch();
} else {
  echo 'Code: '.$dataHelper->errorCode.' '.$dataHelper->errorMessage;
}
```

If the constants for Error Logging are enabled in ```Constants.php```  
then error logging will work automatically. 

Finding one row of data,

To find a single row of data use the 'find' method.

```php
if($dataHelper->find('*','id',$id,$tableName,'Not found message')) {
  echo 'item exists';
} else {
  echo 'Code: '.$dataHelper->errorCode.' '.$dataHelper->errorMessage;
}
```

### Transactions

To start a transaction:

```php
$dataHelper->beginTransaction();
```

To rollback a transcation:

```php
$dataHelper->rollback();
```

To commit a transaction:

```php
$dataHelper->commit();
```

### Transactional Query

If a transaction is started and a query fails, the 'DataabseHelper' class with perform a rollback automatically.

```php
if($dataHelper->beginTransaction()) {
  if($users = $dataHelper->query("SELECT id FROM users")) {
    while($user = $users->fetch()) {
      if($dataHelper->query("DELETE FROM useres WHERE id=:id",array(':id'=>$user['id']))) {
        if($dataHelper->commit()) {
          echo 'Query Successful';
        }
      }
    }
  }
}
echo 'Code: '.$dataHelper->errorCode.' '.$dataHelper->errorMessage;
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