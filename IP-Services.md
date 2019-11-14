IP Services are used for tracking of clients, sucha as source IP address and what client is being used.  
IP Services gets the info and can store and retrieve the info.

### API Endpoints

To use this class unmodified in your API you can simply create a new instance in your `api.php` file and pass `true` in the constructor and it will now be available to your API.

```php
try {
    new IPServices(true);
} catch ($e) {
    // handle error
}
```

### Endpoints:

* ```GET /traffic```
* ```GET /traffic/count/number```
* ```GET /traffic/:id```
* ```GET /traffic/search/:query```
* ```PUT /visit``` **PUBLIC ENDPOINT**

## Get IP Address

```php
$ip = IPServices::getIP()
```

## Get Client

```php
$client = IPServices::getClient();
```

### IP Storage Functions

Requires an instance object of ```IPServices``` class.

## Save Visitor

```php
try {
    $ipServices->logVistitor();
} catch(Exception $e) {
    echo $e->getMessage();
}
```

## Get Visitor Logs

Method can be called without any paramters and should be if being called the first time.  
Method takes parameters, ```$sinceID```,```$maxID```, and ```$limit```

```php
try {
    $logs = $ipServices->getVisitors();
} catch(Exception $e) {
    echo $e->getMessage();
}
```

## Get a Visitor

```php
try {
    $visitor = $ipServices->getVisitor($logID);
} catch(Exception $e) {
    echo $e->getMessage();
}
```