### Constants

Located in the ```Constants.php``` file are the table names and a few other configuration strings required for the framework.  

While most are required some are optional.

### Required Constants

For accessing the database

```php
const URL = 'database_url:port';
```

```php
const USER = 'db_user';
```

```php
const PASSWORD = 'db_password';
```

```php
const DB = 'db_name';
```

### Optional Constants

For Email templates and subscriptions

```php
const EMAIL_TEMPLATES = 'email_templates_tbl';
```

```php
const EMAIL_TEMPLATE_EDITS = 'email_template_edits';
```

For Push Notifications

```php
const PUSH_UUID = 'push_uuid'; 
```

For Tokens

```php
const TOKENS = 'tokens'
```

For Error Logging

```php
const ERROR_URL = 'error_db_url:port';
```

```php
const ERROR_USER = 'error_db_user';
```

```php
const ERROR_PASSWORD = 'error_db_password';
```

```php
const ERROR_DB = 'error_db_name';
```

```php
const ERRORS = 'errors_tbl_name';
```