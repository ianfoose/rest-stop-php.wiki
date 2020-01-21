Deploy the contents of the directory, v1 folder and the .htaccess file into the host of your choice.  
The .htaccess file is important to make the API routing work.

The root directory is **api**, you may change this but will need to update the appropriate properties for this to work.

**NOTE:** Sometimes the .htaccess file does not get copied over and you have to create it on your server, also check that your Web server supports htaccess files and that they are enabled in the settings.  See below for more details on this.

### Install

1. Create a database and credentials and run the script ```default_database.sql`
in that database to build the required data tables for he framework.
2. Configure `config.json` and set your environment variables and database credentials and other keys.
3. Test the default endpoint `GET /`, you should get the name of your API back.

### Modules

Refer to the [Modules](https://github.com/ianfoose/rest-stop-php/wiki/Modules) page for more information.

### Dependencies:

If you have any dependencies it's important that they are not stored in the `api_utilities` directory as they will be deleted when you copy in the updated repo.  It's recommended to put them in a directory call `lib` in your api version directory, for example `api/v1/lib`.

## Environment Setup

### Production:

When deploying to production it is important to make sure that htaccess works and that you can access your API endpoints, it's also important to set the "environment" key in your config file to "production" to enable logging and disable error output to the client;

### For Development:

You can typically set the "environment" key to "development" in your config file while developing.

## URL Rewriting

To ensure that API routing works properly you need URL Rewriting enabled, Nginx, Apache and IIS all need different configurations for this to work.  For IIS and Apache the .htaccess or web.config file will need to place in the web root of the API directory location.

### IIS

If using an **IIS** (Internet Information Services - Microsoft) then you will need to use the `web.config` file to configure your rewrite rules as IIS does not use htaccess.

For a complete IIS setup guide, visit the [IIS website](https://support.microsoft.com/en-us/help/323972/how-to-set-up-your-first-iis-web-site)

### Apache

Sometimes the .htaccess file is not downloaded due to GitHub restrictions, if it's not present manually create it at the API root directory, save it as ```.htaccess```

Sometimes with a fresh install of apache the API will return a 500 Internal Server Error, this is due to htaccess not being enabled under the configuration settings of apache.  First ensure that ```AllowOverride All``` is set under your root web directory section, also try enabling a2enmod, ```sudo a2enmod rewrite```

.htaccess body:
```
RewriteEngine On

RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-l

RewriteRule ^([^/]+)/([^/]+) $1/api.php [QSA,L]

# for empty requests
RewriteRule ^([^/]+)/ $1/api.php [QSA,L]
```

For a complete Apache setup guide, visit the [Apache website](http://httpd.apache.org/docs/)

### Nginx

For Nginx you will need to use the the location directive in the [`api.conf`](https://github.com/ianfoose/rest-stop-php/blob/master/api.conf) file in your Nginx configuration file for the API to route correctly.  If your API is at a different root than `api`, you will need to set that appropriately in the location.  Add the location directive under your `http` and `server` directive.

**NOTE:** You will need a location directive for each version of your API in order for routing to work correctly.

Example:

```
location /<api-dir-location>/<api-version-dir> {
    try_files $uri /<api-dir-location>/<api-version-dir>/api.php;
}
```

For a complete Nginx setup guide, visit the [Nginx website](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/)

## Upgrade

Hopefully you will get the chance to update your API and be even more successful than before!  Our framework makes upgrades as painless as possible, but there are a few key areas that need special attention.  Typically when updating dependencies such as this, you would create a new version and copy your [`api.php`](https://github.com/ianfoose/php-rest-api/wiki/API-File) and your [`config.json`](https://github.com/ianfoose/php-rest-api/wiki/Config) file over, but sometimes you need to update the current version due to security or bug fixes, follow the steps below for how to do that.

The main components under the `api_utilities` directory can overwrite your previous API versions utilities.

It's important to run any `update.sql` scripts in the `api/<version>sql` directory to ensure that your schema is compatible with your API, more on that [here](https://github.com/ianfoose/php-rest-api/wiki/Database#updating)

It's also important to edit older API versions if you made a major schema change and need backwards compatibility.

If you have any dependencies, see the [dependencies section](https://github.com/ianfoose/rest-stop-php/wiki/Setup/_edit#dependencies) for info on how to set them up.

Finally, add any new keys to your [`config.json`](https://github.com/ianfoose/php-rest-api/wiki/Config) that you might need and remove any that have been deprecated. 