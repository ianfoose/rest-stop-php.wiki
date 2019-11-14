EmailServices manages email subscriptions and an email template system to save email templates and fill the with data.

All methods must be called from an ```EmailServices``` Object.

### API Endpoints

To use this class unmodified in your API you can simply create a new instance in your `api.php` file and pass `true` in the constructor and it will now be available to your API.

```php
try {
    new EmailServices(true);
} catch ($e) {
    // handle error
}
```

### Endpoints:

* ```GET /email/templates```
* ```GET email/templates/count/number```
* ```GET /email/template/:id```
* ```DELETE /email/template/:id```
* ```PUT /email/template```
* ```DELETE /email/template/:id```
* ```PUT /email/subscribe/:email```
* ```DELETE /email/unsubscribe/:email```
* ```GET /email/subscriptions```
* ```GET /email/subscription/:id```
* ```GET /email/subscriptions/search/:query```
* ```GET /email/subscriptions/count/number```

## Templates

### Create a Template

This method creates an Email Template in the database.

Parameters:
* name of the template.  
* template text itself, most of the time this is HTML or some other markup language.
* id of the user creating the template.  If a user accounting system is  
not being used then any value can be passed in or left empty.

```php
try {
    $emailServices->createTemplate('Default Template', '<body>template body</body>', 57575);
} catch(Exception $e) {
    echo $e->getMessage;
}
```

### Edit a Template

This edits an Email Template in the database.

* template id,  
* template name,  
* template body, and the    
* user id, which is optional.

```php
try {
    $emailServices->editTemplate(1232423, 'Default Template', '<body>new template body</body>', 348484);
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Template Edits

Parameters:
* template id,  
* since id,  
* max id,  
* fetch limit,  
* deleted (Optional) default is everything  

The only required parameter is the template id.

```php
try { 
    $emailServices->getEmailTemplateEdits(13494, 3, 9, 60, '1');
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Get a Template

The only parameter is the template id.

```php
try {
   $emailServices->getTemplate(2343243);
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Get Templates

All parameters are optional.  If you would like to fetch all or this is your first time fetching, then leave all empty.

* sinceID, the id of the last item.  
* maxID, the maximum that you want to go.  
* limit, how many you want.
* deleted status.  Set this accordingly to filter out templates.

```php
try {
    $templates = $emailServices->getTemplates();
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Get Total Number of Templates

The only parameter is optional and filters out deleted email templates.  

Setting this to '1' gets only deleted and '0' only active, leaving blank fetches all.

```php
try {
    echo 'Total: '.$emailServices->getTotalEmailTemplates();
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Delete a Template

The first parameter is the templateID, the id of the template.  

The second and optional parameter is the user ID.

```php
try {
    $emailServices->deleteTemplate(5839823, 3437);
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Template Substitution

To fill a template provide the body from a template object or custom a valid string and a key value array containing the values to be filled.  

Note: The key value array can contain optional values, if they are not found in the template they are skipped without error.

```php
try {
    $tokens = ['First_Name'=>'John','Last_Name'=>'Smith'];
    $template = $template['body'];

    $emailServices->fillTemplate($tokens,$template);
} catch(Exception $e) {
    echo $e->getMessage();
}
```

## Subscriptions

### Get Total Number of Subscribers

The only parameter is optional and is used to filter out the inactive subscriptions.

```php
try {
    $emailServices->getEmailSubscriptionTotal();
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Get Email Subscribers

All parameters are optional.  If you would like to fetch all or this is your  
first time fetching, then leave all empty.

The first parameter is the sinceID, the id of the last item.  

The second parameter is the maxID, the maximum that you want to go.  

The third parameter is the limit, how many you want.

The fourth and final parameter is the deleted status.  Set this accordingly to filter out subscribers.

```php
try {
    $emailServices->getEmailSubscribers();
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Add an Email Subscriber

```php
try {
    $emailServices->addSubscriber('johnsmith@example.com');
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Remove an Email Subscriber

```php
try {
    $emailServices->removeSubscriber('johnsmith@example.com');
} catch(Exception $e) {
    echo $e->getMessage();
}
```