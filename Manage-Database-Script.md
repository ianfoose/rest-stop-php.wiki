The PHP script [manage_db.php](https://github.com/ianfoose/rest-stop-php/blob/master/v1/manage_db.php) may be used to create and update your API database.

**NOTE:** It's recommend that you manual create your database before running this script as the script currently assumes that your database exists, this database must be the same as the one defined in your "**db**" key in the [config.json](https://github.com/ianfoose/rest-stop-php/wiki/Config) file.

## Options:

### Database Operation:
* install - runs database scripts for API and included API Modules.
* update - runs updates.sql scripts for API and included API Modules.

### Database Options:
* base - if specified only runs the base database and updates script, leave blank if you would like all scripts to run including API Modules.
* backup - if specified this will make a backup sql file of your current API database before performing database operations.

## Install

```php manage_db.php install```

### Base Database Only

```php manage_db.php install base```

## Update

```php manage_db.php update```

## Backup

```php manage_db.php <install|update> backup```



