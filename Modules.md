The core functionality of the Rest Stop framework is broken out into modules.  This decreases the number of files that need to be manually altered/merged when updating the framework in an existing project.

## Modules

* [ErrorLogger](https://github.com/ianfoose/rest-stop-php/wiki/Error-Logging) **Deprecated**
* [TokenServices](https://github.com/ianfoose/rest-stop-php/wiki/Tokens-and-Keys)
* [NotificationServices](https://github.com/ianfoose/rest-stop-php/wiki/Notifications)
* [IPServices](https://github.com/ianfoose/rest-stop-php/wiki/IP-Services)
* [EmailServices](https://github.com/ianfoose/rest-stop-php/wiki/Email-Services)

## Module Structure

The directory name for the module must be the Module name.

* <ModuleName>.php - Make this the same name as the Module/Module directory.
* updates.sql - Contains any database updates for the module.
* database.sql - Contains the initial database and or data.

## Modules Directory Location

```<api_path>/<version>/modules```

## Management

To add a custom module or update an existing module is as simple as adding/replacing the **module directory** into the **modules directory**.

To apply updates or create database tables for modules, follow the instructions for the [Manage Database Script](https://github.com/ianfoose/rest-stop-php/wiki/Manage-Database-Script).