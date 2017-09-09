# Steps
* Create project on [firebase console](https://console.firebase.google.com).
* Add your t 2) ype of application (Here I am adding android application as per my need)
* Download the google-services.json file from that application and add that file to the android project in ### /apps folder.
* Add dependencies to the build.gradle(app) and build.gradle(project) as below:  

 1) First, add rules to your root-level build.gradle file, to include the google-services plugin and the Google's Maven repository:
 ````buildscript {
     // ...
     dependencies {
         // ...
         classpath 'com.google.gms:google-services:3.1.0' // google-services plugin
     }
 }

 allprojects {
     // ...
     dependencies {
         // ...
         maven {
             url "https://maven.google.com" // Google's Maven repository
         } 
     }
 }
 ````
 2) Then, in your module Gradle file (usually the app/build.gradle), add the apply plugin line at the bottom of the file to enable the Gradle plugin:
````apply plugin: 'com.android.application'

 android {
   // ...
 }

 dependencies {
   // ...
   compile 'com.google.firebase:firebase-core:11.2.2'
   
   // Getting a "Could not find" error? Make sure you have
   // the latest Google Repository in the Android SDK manager
 }

 // ADD THIS AT THE BOTTOM
 apply plugin: 'com.google.gms.google-services'
 ````
 Now sync your android project. So now the set-up is ready.

> NOTE : Your installed version of Firebase SDK in your android project and on your firebase console project should be same.

***

* To use this service, In android you will have to create your two services and you will have to extend those from ### FirebaseMessagingService and ### FirebaseInstantIdService .

* Add this in manifest file of your project.

````
 <service
        android:name=".FBInstanceIdService">
        <intent-filter>
            <action android:name="com.google.firebase.INSTANCE_ID_EVENT"/>
        </intent-filter>
    </service>

    <service
        android:name=".FBMessagingService">
        <intent-filter>
            <action android:name="com.google.firebase.MESSAGING_EVENT"/>
        </intent-filter>
    </service>
````
* Add internet permission to manifest file.
`<uses-permission android:name="android.permission.INTERNET" />`

* Add above declared service classes.
````
public class FBInstanceIdService extends FirebaseInstanceIdService{

    public static String TAG = "NOTIFICATION_ID";
    private static String deviceToken = "";

    public static String getDeviceToken() {
        if (deviceToken.equals("")) {
            deviceToken = FirebaseInstanceId.getInstance().getToken();
        }
        Log.i(TAG, "getDeviceToken: " + deviceToken);
        return deviceToken;
    }

    @Override
    public void onTokenRefresh() {
        // Get updated InstanceID token.
        String refreshedToken = FirebaseInstanceId.getInstance().getToken();
        Log.d(TAG, "Refreshed token: " + refreshedToken);

        // If you want to send messages to this application instance or
        // manage this apps subscriptions on the server side, send the
        // Instance ID token to your app server.
        sendRegistrationToServer(refreshedToken);
    }
    private void sendRegistrationToServer(String refreshedToken) {
    }
}

````

````
public class FBMessagingService extends FirebaseMessagingService{

    private static final String TAG = "MyFirebaseMsgService";
    /**
     * Called when message is received.
     *
     * @param remoteMessage Object representing the message received from Firebase Cloud Messaging.
     */
// [START receive_message]
    @Override
    public void onMessageReceived(RemoteMessage remoteMessage) {

    // TODO(developer): Handle FCM messages here.
        Log.d(TAG, "From: " + remoteMessage.getFrom());
    // Check if message contains a data payload.
        if (remoteMessage.getData().size() > 0) {
            Toast.makeText(this, "Got the notification", Toast.LENGTH_SHORT).show();
            Log.d(TAG, "Message data payload: " + remoteMessage.getData());
            sendNotification(remoteMessage.getMessageType());
        }
    // Check if message contains a notification payload.
        if (remoteMessage.getNotification() != null) {
            Toast.makeText(this, "Did not get the notification", Toast.LENGTH_SHORT).show();
            Log.d(TAG, "Message Notification Body: " + remoteMessage.getNotification().getBody());
        }
    }


    /**
     * Create and show a simple notification containing the received FCM message.
     *
     * @param messageBody FCM message body received.
     */
    private void sendNotification(String messageBody) {
        NotificationCompat.Builder builder =
                new NotificationCompat.Builder(this)
                        .setSmallIcon(R.drawable.demo_cube)
                        .setContentTitle("FCM Notifications Example")
                        .setContentText(messageBody);

        Intent notificationIntent = new Intent(this, NotificationFragment.class);
        PendingIntent contentIntent = PendingIntent.getActivity(this, 0, notificationIntent,
                PendingIntent.FLAG_UPDATE_CURRENT);
        builder.setContentIntent(contentIntent);

        // Add as notification
        NotificationManager manager = (NotificationManager) getSystemService(Context.NOTIFICATION_SERVICE);
        manager.notify(0, builder.build());
    }
}
````

* Now we are done with adding firebase in Android Application.Now you can login to firebase console and can send notification from console and check it.

* [Reference ](https://firebase.google.com/docs/cloud-messaging/)

