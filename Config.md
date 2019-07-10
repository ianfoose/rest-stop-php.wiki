# API Configuration

The config.json file lives at the root of your API directory, this contains all your settings such as timezone, database connection, and tables names.

A typical config.json

```
{
	"name": "My API",
	"log_errors": true,
	"database": {
		"type": "mysql",
		"url": "localhost",
		"port": 3306,
		"user": "root",
		"password": "root",
		"db": "sakila",
		"limit": 40
	},
	"dev-database": {
		"type": "mysql",
		"url": "localhost",
		"port": 3306,
		"user": "root",
		"password": "root",
		"db": "sakila",
		"limit": 40
	},
	"date": {
		"timezone": "UTC"
	},
	"environment": "development",
	"development": {
		"errors": true,
		"display_warnings": false
	},
	"cors": "Access-Control-Allow-Origin: *",
	"notifications": { },
	"email": { },
	"tokens": {
		"prefix": "api-token",
		"secret": "api123456"
	},
	"tables": {
		"email_subscriptions": "email_subscriptions",
		"tokens": "tokens",
		"errors": "errors",
		"uuid": "push_tokens",
		"push_uuid": "push_tokens",
		"traffic": "traffic_logs"
	},
	"format": "json"
}
```
## Name

The name of your site or api, useful for logging and debugging.

`"name": "My API"`

## Environment

The environment option provides an easy interface for deploying for production or debugging.  

### Development

When "development" is set error logging is disabled and errors are sent to the client.

`"environment": "development"`

### Production

When "production" is set error logging is enabled and errors are not sent to the client, while you can develop with this option on it is much harder to trace bugs.

`"environment": "production",`

### Format

The default format for API Responses.  The default is JSON but it can be set to another type such as XML.

`"format": "json"`

Accepted Formats

* JSON
* XML
* CSV **(Coming Soon)**

### Tables

This contains all of your table names in your database, of course this is optional for your tables but it provides a centralized mapping to your table names to avoid manual re factoring.

Example:

`"user_log":"user_visit_log"`

There are 2 ways to use in the API Classes

The first is by accessing the tables array. 
```php 
$this->tables['user_log']
```

The second is by calling the table name as a Constant, note that the table name is all upper-case.
```php
echo USER_LOG; // outputs user_log
```

The table keys below are reserved for internal use, if using their associated classes you must not change the keys or else an Exception will be thrown. 

* email_subscriptions - EmailServices
* tokens - TokenServices
* push_uuid - NotificationServices
* errors - ErrorLogger
* traffic - IPServices

