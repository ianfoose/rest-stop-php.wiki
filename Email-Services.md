### Email Services

EmailServices manages email subscriptions and an email template system to save email templates and fill the with data.

All methods must be called from an ```EmailServices``` Object.

## Templates

### Create a Template

The first parameter is the name of the template.  

The second is the template text itself, most of   
the time this is HTML or some other markup language.

The third and final parameter is the id of the user  
creating the template.  If a user accounting system is  
not being used then any value can be passed in or left empty.

```php
try{
    $emailServices->createTemplate('Default Template', '<body>template body</body>', 57575);
} catch(Exception $e) {
    echo $e->getMessage;
}
```

### Edit a Template

The first parameter is the template id,  
the second parameter is the template name,  
the third is the template body, and the    
last is the user id, which is optional.

```php
try {
    $emailServices->editTemplate(1232423, 'Default Template', '<body>new template body</body>', 348484);
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Template Edits

The first parameter is the template id,  
The second parameter is the since id,  
the third parameter is the max id,  
the fourth parameter is the limit,  
and the last parameter is the deleted   
option.  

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

All parameters are optional.  If you  
would like to fetch all or this is your  
first time fetching, then leave all empty.

The first parameter is the sinceID, the id  
of the last item.  

The second parameter is the maxID, the maximum  
that you want to go.  

The third parameter is the limit, how many  
you want.

The fourth and final parameter is the deleted status.  
Set this accordingly to filter out templates.

```php
try {
    $templates = $emailServices->getTemplates();
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Get total number of templates

The only parameter is optional and  
filters out deleted email templates.  

Setting this to '1' gets only deleted and  
'0' only active, leaving blank fetches all.

```php
try {
    echo 'Total: '.$emailServices->getTotalEmailTemplates();
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Delete a Template

The first parameter is the templateID,  
the id of the template.  

The second and optional parameter is the  
user ID.

```php
try {
    $emailServices->deleteTemplate(5839823, 3437);
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Template Filling

To fill a template provide the body from a template object  
or custom a valid string and a key value array containing  
the values to be filled.  

Note: The key value array can contain optional values, if they  
are not found in the template they are skipped without error.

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

The only parameter is optional and is used to  
filter out the inactive subscriptions.

```php
try {
    $emailServices->getEmailSubscriptionTotal();
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Get Email Subscribers

All parameters are optional.  If you  
would like to fetch all or this is your  
first time fetching, then leave all empty.

The first parameter is the sinceID, the id  
of the last item.  

The second parameter is the maxID, the maximum  
that you want to go.  

The third parameter is the limit, how many  
you want.

The fourth and final parameter is the deleted status.  
Set this accordingly to filter out subscribers.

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
    $emailServices->ddSubscriber('johnsmith@example.com');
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