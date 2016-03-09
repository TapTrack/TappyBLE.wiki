Before reading this section, it is advisable to develop a basic familiarity with how a `Service` is used on Android. If you are not familiar with how to use a `Service`, there is a [section of the Android Developer Guide dedicated to the topic](http://developer.android.com/guide/components/services.html).

# Gradle Dependencies
```groovy
compile 'com.taptrack.tcmptappy:tappyble-service:0.2.0'
```

# Setup
```xml
        <service
            android:name="com.taptrack.tcmptappy.tappy.ble.service.TappyBleCommunicationsService"
            android:process=":tcmpcomm"
            android:exported="false" />
```
Note that the communication service is designed to run in a separate process from the application. If you wish to run it in the same process, you can do that as well, although it may cause some UI jank.
