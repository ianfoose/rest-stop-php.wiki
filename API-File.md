This file is where all the magic happens.  

Configuration of this file is important and unintended changes or modifcations to some parts of the code or inheritance may throw errors.  

The api.php file consists of a main class ```API``` which inherits from the ```APIHelper``` class.  

The ```APIHelper``` class takes care of all the processing and setup.

Include all of your other class files here that contain routes for the API.

Construct the parent class.

```parent::__construct(); ```

Also be sure to set the desired timezone, this is important for proper time formating.  
By default it's set to UTC.

## Cross Origin Support



Put any other routes in the constructor method of the class.

A general catch all route for blank routes.

```php
Router::all('/',function() {
  return 'My API';
});
```

## API Security


Finally...  Run the API!

```php
$api = new API();
$api->run();
```