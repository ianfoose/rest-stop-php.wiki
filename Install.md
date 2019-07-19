Deploy the contents of the directory, v1 folder and the .htaccess file into the host of your choice.  
The .htaccess file is important to make the API routing work.

The root directory is **api**, you may change this but will need to update the appropriate properties for this to work.

**NOTE:** Sometimes the .htaccess file does not get copied over and you have to create it on your server, also check that your Web server supports htaccess files and that they are enabled in the settings.  See below for more details on this.

### Install

1. Create a database and credentials and run the script ```default_database.sql`
in that database to build the required data tables for he framework.
2. Configure `config.json` and set your environment variables and database credentials and other keys.
3. Test the default endpoint `GET /`, you should get the name of your API back.

For Production:

When deploying to production it is important to make sure that htaccess works and that you can access your API endpoints, it's also important to set the "environment" key in your config file to "production" to enable logging and disable error output to the client;

For Development:

You can typically set the "environment" key to "development" in your config file while developing.

### URL Rewriting

To ensure that API routing works properly you need URL Rewriting enabled, Nginx, Apache and IIS all need different configurations for this to work.  For IIS and Apache the .htaccess or web.config file will need to place in the web root of the API directory location.

### IIS

If using an **IIS** (Internet Information Services - Microsoft) then you will need to use the `web.config` file to configure your rewrite rules as IIS does not use htaccess.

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

### Nginx

For Nginx you will need to use the the location directive in the `api.conf` file in your Nginx configuration file for the API to route correctly.  If your API is at a different root than `api`, you will need to set that appropriately.  Add the location directive under your `http` and `server` directive.  



