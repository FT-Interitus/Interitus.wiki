Interitus has his own Notification API to send Informations to the User
And it can be used in every Position in the code

## How to Create a Notification ##
A Notification can only be displayed once per instance.

Create a Notification:
```java
Notification notification = new Notification(Texture icon, String title, String Message);
```
Parameters you can add:

1. The Notification won't disappear but when it doesn't fit on the screen it will disappear though.

```java
notification.setStayalive(boolean stayalive);
``` 
2. If false it isn't possible that the Notification will disappear.
```java
notification.setCloseable(boolean closeable);
``` 

3.  Set the value of the ProgressBar in the Notification.

     If the value is -1 (default) the ProgressBar will be hidden.

     Note that the Notification will automatically expire if StayAlive is false (default)
```java
notification.setProgressbarvalue(int progressbarvalue);
``` 

4. Set the time after the Notification will expire and disappear.

   Note that this parameter doesn't affect the display time after sending the Notification to the NotificationManager.
```java
notification.setAlivetime(int alivetime);
``` 

4. Set if the Notification swips in
```java
notification.rollin(boolean animate);
``` 

## Send Notification ##
To sent the Notification simple call:

```java
NotificationManager.sendNotification(notification);
``` 
That will return true if the operation was successful


If you want to close the Notification (useful if closeable = false or if Stayalive = true) call:

```java
notification.close();
``` 

## ## 

Tipp:

Every Parameter will return the Notification itselfs that allows you for example to do this:

```java
Notification notification = new Notification(Texture icon, String title, String Message).setCloseable(false).setProgressbarvalue(0);
```

