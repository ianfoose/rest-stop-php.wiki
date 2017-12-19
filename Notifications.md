### Notifications

This class provides a simple way to send emails and push notifications.

## Setup

When intializing this class there are a few settings that need to be passed to it.  
Depending on what platform(s) you need, you will need to setup up the appropriate  
configuration array for each.

```php
$email = array(
  'ssl'=>true
  'username'=>'user@server.com',
  'passsord'=>'emailpassword',
  'server'=>'mail@server.com',
  'port'=>465
);

$android = array(
  'key'=>'api_key',
  'url'=>'gcm_url'
);

$ios = array(
  'ssl'=>'path_to_cert',
  'passpharse'=>'cert_passphrase',
  'url'=>'apns_url'
);

$windows = array(
  'channel'=>'channel_name'
);

$notificationServices = new NotificationServices($email, $android, $ios, $windows);
```

## APNS

## Send Notification

```php

```

## Microsoft

## Send Notification

```php

```

## Google Messages

## Send Notification

Sending an android notification takesa few parameters.  
The first is the data to send, the second is the  
device id which you provide from some source, and the third  
determines if it's displayed on the lock screen as a notification  
or just a background notification if set to 'false'.

```php
try {
  $notificationServices->android($data, $reg_id, true);
} catch(Exception $e) {
  echo 'Error '.$e->getMessage();
}
```

## Email

## Send Email

```php

```