## DataHelper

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