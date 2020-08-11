# API Configuration

The [config.json](https://github.com/ianfoose/rest-stop-php/blob/master/v1/config.json) file lives at the root of your API directory, this contains all your settings such as timezone, database connection, and tables names.

You may want to consider adding this file to your **.gitignore** file as it contains sensitive/platform specific information, do this if required or if you will be providing a different configuration on the server.

## Environment Specific Configuration

The default environment value is 'dev', this is to prevent any production level changes from taking place, the production environment identifier is 'prod'.  See the below section on "Environment" to setup your config file for multiple environments.

A typical config.json

```
{
	"name": "My API",
	"log_errors": true,
        "error_log": "",
	"database": {
		"type": "mysql",
		"host": "localhost",
		"port": 3306,
		"user": "root",
		"password": "root",
		"db": "sakila",
		"limit": 40
	},
	"development-database": {
		"type": "mysql",
		"host": "localhost",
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
	"cors": "*",
	"methods": "GET PUT POST DELETE OPTIONS",
	"notifications": { },
	"email": { },
	"tokens": {
		"prefix": "api-token",
		"secret": "api123456"
	},
        "table-compatibility": {
            "table_name_key": "table_name"
        },
        "rate_limiting": {
                "auto_enforce": true,
		"interval": 3,
		"max_requests": 100
	},
	"format": "json"
}
```
## Name

The name of your site or api, useful for logging and debugging.

`"name": "My API"`

## Error Logging

The "log_errors" key is a boolean flag to determine if errors should be logged.  This flag is automatically set depending on your environment but may be overridden here.

The "error_log" key stores a path to your error log file if you prefer to use a different file than the default PHP error log.

## Database

The database portion of the config file is used for connecting to the database.  Some options are optional while others are required.  When in development it is a best practice to have a database dedicated for development only, this may be hosted local or remote.  In order to access it all you have to do is copy the database block of JSON and change the key from "database" to "dev-database", the API will automatically use this is the environment key is set to "development.  If you are using the "dev-database" configs and only need to change a few properties such as the username and or DB host then just include the differences and the API will merge the development configs with the production configs.

Parameters:
- Type The database server type, mysql, oracle... 
- URL The database host, localhost, FQDN...
- Port The database port to connect on, leave blank for the default port.
- User The database user to connect as.
- Password The user's password to connect as.
- DB The database that you will be accessing.
- Limit The default fetch limit, this can be manually overridden if you send a manual query.
	
## Date

The time zone that will be used to format dates, the field is a mysql time zone type.
	
```json
"date": { 
    "timezone": "UTC" 
}
```

## Base URL

This configuration key is optional but needs to be set if you change the name of the root directory from `api` to something else.  The API will need this URL scheme to route requests correctly and you would set the key as follows.

```json
"base_url": "/my_api"
```

## Environment

The environment option provides an easy interface for deploying for production or debugging, the 2 common environments are **dev** and **prod**, however you may specify your own "environment" name and create properties that are prefixed with the environment name.  For example the "database" property block will be prefixed with your environment name such as "dev" or "qa" to become "dev-database" and "qa-database" respectively and will only be used when the environment property is set to that environment name.

### Development

When "dev" is set error logging is disabled and errors are sent to the client.

`"environment": "dev"`

### Production

When "prod" is set error logging is enabled and errors are not sent to the client, while you can develop with this option on it is much harder to trace bugs.

`"environment": "prod",`

## CORS

Currently CORS is supported on a global level only for all API endpoints.

### CORS Hosts

This property may be a string or array of allowed hosts.  By default all hosts are allowed, it's recommended to lock down access to your API by properly configuring your CORS hosts.  See https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS for more details.

`"cors":"*",`
or
`"cors":["http://localhost","http://localhost:3000"],`

## Methods

The key "methods" controls which methods are allowed, by default all are allowed, modify these to suit your needs.

### HTTP Status Codes

You can provide custom messages for HTTP Status codes, for example a 404 by default sends the message, `not found`.  If you would would like to customize this you may do so by setting it in the `status_responses` key.  Any codes not specified will default to the default messages.

```json
"status_responses": {
    "404": "This item is not found",
    "500": "This server is broken"
}
```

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

* email_subscriptions - [EmailServices](https://github.com/ianfoose/php-rest-api/wiki/Email-Services)
* tokens - [TokenServices](https://github.com/ianfoose/php-rest-api/wiki/Tokens)
* push_uuid - [NotificationServices](https://github.com/ianfoose/php-rest-api/wiki/Notifications)
* errors - [ErrorLogger](https://github.com/ianfoose/php-rest-api/wiki/Error-Logging)
* traffic - [IPServices](https://github.com/ianfoose/php-rest-api/wiki/IP-Services)

### Rate Limiting

Rate Limiting configs are used to configure API level rate limiting.  

* auto_enforce - If set to true, this will automatically rate limit requests using the default rate limiter handler without modifying your API route handlers.
* interval - The amount of time that a client can make the max amount of requests as defined in the ```max_requests``` option.
* max_requests - The maximum amount of requests a client can make within the defined ```interval``` option.

### Response Format

The default format for API Responses, the default is JSON, see [supported formats](https://github.com/ianfoose/php-rest-api/wiki/Response-Formats#supported) for a list of compatible formats.

`"format": "json"`