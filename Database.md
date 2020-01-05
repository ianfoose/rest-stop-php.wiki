While the API framework does nit fully manage your database server, it does make managing easier.  In the `sql` directory under each version folder you will find 2 main files, `database.sql` and `updates.sql`.  While these files are not required they aid in quickly creating your database and updating a production database to reflect any changes in your current API version.  The scripts on their own include the base database that the framework uses, but there is a section for you to add your schema or you can include another file with your scheme, however you are in charge of your database workflow.

**NOTE:** Contents of these files can be modified and tables changed but you will have to manually reconfigure the API to use the changed values, if you just need to change table names you can use the tables field in the [config file](https://github.com/ianfoose/php-rest-api/wiki/Config) to set them. 

**Warning:** The script(s) have been tested before being committed but it's your responsibility to ensure that anything you add is tested and works before committing changes to your API.

It's recommend to use the [Manage DB Script](https://github.com/ianfoose/rest-stop-php/wiki/Manage-Database-Script) to install and update your database however you may manually run the scripts as described below.

## Creating

After starting your API project you will need to create the database to contain the data, do this by running the script `database.sql` in the database manager of your choice.  This file contains the base tables specified by the framework and you should add a section with your database schema here to make it easier to deploy.

## Updating

When you have a database in production it's important to be able to update the database and keep all data safe, it's up to you to follow best practices in the `updates.sql` script.  In order to run the script, open your database management application of your choice and run the script.  If you have made changes to table or database names be sure to update the appropriate [config](https://github.com/ianfoose/php-rest-api/wiki/Config) values which may be in previous versions to reflect changes.  In some cases you will need to deprecate previous versions of your API if the change is too complex or you don't want to change the code.
 