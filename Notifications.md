This class provides a simple way to send emails and push notifications.

## Setup

When initializing this class there are a few settings that need to be passed to it.  
Depending on what platform(s) you need, you will need to setup up the appropriate  
configuration array for each.

All configurations are optional but are required to send notifications.

### API Endpoints

To use this class unmodified in your API you can simply create a new instance in your `api.php` file and pass `true` in the constructor and it will now be available to your API.

```php
try {
    new NotificationServices(true);
} catch ($e) {
    // handle error
}
```

### Endpoints:
* ```POST /notification/send```		
* ```GET /push/tokens/user/:id```			
* ```DELETE /push/token/:token```			
* ```PUT /push/token```
* ```GET /notifications/:userID```		   
* ```GET /notifications```		   
* ```GET /notification/:id```		 
* ```DELETE /notification/:id```
* ```GET /notification```
* ```POST /notification/:id/read```

### Email Configuration

```php
$email = array(
  'ssl'=>true
  'username'=>'user@server.com',
  'password'=>'emailpassword',
  'server'=>'mail@server.com',
  'port'=>465
);
```

### Google Configuration

```php
$android = array(
  'key'=>'api_key',
  'url'=>'gcm_url'
);
```

### iOS Configuration

```php
$ios = array(
  'ssl'=>'path_to_cert',
  'passphrase'=>'cert_passphrase',
  'url'=>'apns_url'
);
```

### Windows Configuration

```php
$windows = array(
  'channel'=>'channel_name'
);
```

### Create Class

```php
$notificationServices = new NotificationServices($email, $android, $ios, $windows);
```

### Send a Notification

The first parameter is the data array that will be sent, the second is the token for the push notification service.  The third and final is the platform.

## Valid Platform Names:

- apple
- google
- microsoft

```php
try {
    $notificationServices->sendNotification($data, '38732783782', 'apple');
} catch(Exception $e) {
    echo $e->getMessage();
}
```

## Sending by Platform

Typically there is no need to send notifications by individual platforms, however, you can by calling the appropriate functions for each platform.   

## APNS

### Send iOS Notification

```php
try {
    $notificationServices->OS($data, $devicetoken);
} catch(Exception $e) {
    echo $e->getMessage();
}
```

## Microsoft

### Send Notification

```php
try {
    $notificationServices->WP($data, $uri);
} catch(Exception $e) {
    echo $e->getMessage();
}
```

## Google Messages

### Send Notification

Sending an android notification takes a few parameters.  
The first is the data to send, the second is the  
device id which you provide from some source, and the third  
determines if it's displayed on the lock screen as a notification  
or just a background notification if set to 'false'.

```php
try {
    $notificationServices->android($data, '<registration_id>', true);
} catch(Exception $e) {
    echo 'Error '.$e->getMessage();
}
```

## Email

### Send Email

The first parameter is the receivers email address, the second is the sender email address.  
The third parameter is the name of the sender.  The fourth parameter is the subject and the fifth is  
the body of the email, which can be a type of markup, if the body does contain markup, set the last parameter  
to ```true```, if not set to ```false``` or leave empty.  

```php
try {
    $notificationServices->sendEmail('user@user.com','sender@sender.com','Sender Name','Subject','Body text',false);
} catch(Exception $e) {
    echo $e->getMessage();
}
```

## Local Notifications

Local notifications are useful for logging or when a push notification system is not needed.

### Send a Local Notification

**Parameters**

* **$userID** The id of the notification's user
* **$objectID** The object of the notification object, default is 0.
* **$type** Type of notification object, default is 'Row'.
* **$event** Notification event, default is 'event'.
* **payload** Notification payload, default is 'null'.

```php
$notificationServices->sendLocalNotification(343, 123456, 'Row', 'Object updated', array('some data'));
```

### Update a Local Notification

Used to update read status on a notification.

**Parameters**

* **notificationID** 
* **readStatus** 1 for read and 0 for unread.

```php
$notificationServices->updateLocalNotification(132321, 1)
```

### Delete a Notification

The only parameter is a valid Notification ID.

```php
$notificationServices->deleteNotification(343)
```  

### Get Notifications
    
**Parameters**

* **filters** Array of query filters, valid filters are ```user_id,object_id,type,event,read```, **Optional**.
* **direction** Query direction, default is ASC, acceptable are 'ASC' and 'DESC'.
* **offset** Pagination offset, default is 0.
* **limit** Pagination limit, default is 40.

```php
$notificationServices->getNotifications(null, 'ASC', 0, 40);
```    

### Get Notification

```php
$notificationServices->getNotification(123456); 
```

### Get Notifications for User

Gets notifications for a single user.

**Parameters**

* **filters** Array of query filters, valid filters are ```object_id,type,event,read```, **Optional**.
* **offset** Pagination offset, default is 0.
* **limit** Pagination limit, default is 40.

```php
getUserNotifications(343, null,0, 40) ;
```    

## Push Notification Token Management

### Save a Token

The first parameter is a unique user id and the second is the token from the push notification service.  
The third and final parameter is the platform name.  

Valid platform names can be found [here](#valid-platform-names)

```php
try {
    NotificationServices::savePushToken($userID, $token, $platform);
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Delete a Token

The only parameter is the token itself.

```php
try {
    NotificationServices::deletePushToken('747474743);
} catch(Exception $e) {
    echo $e->getMessage();
}
```

### Get Tokens for a User

The only parameter is a user id.  The token object contains the token and the platform that it belongs to.  

```php
try {
    $tokens->$notificationServices->getPushTokensForUser(47474);
} catch(Exception $e) {
    echo $e->getMessage();
}
```