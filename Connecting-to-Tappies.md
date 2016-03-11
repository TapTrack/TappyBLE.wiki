This tutorial covers direct use of the TappyBleCommunicationsService. This method of working with the TappyBLE SDK affords the greatest flexibility, but is fairly complicated to implement. As such, it is suggested to check to make sure that you cannot modify the [[Simple Tappy Manager|Simple-Tappy-Manager]] to fit your needs before proceeding. It is also recommended that you only take this approach if you are familiar with Services, multi-threaded programming, and interprocess communication via AIDL.

# Gradle Dependencies
```groovy
compile "com.taptrack.tcmptappy:tappyble-service:${latestVersion}"
```

# Setup
```xml
        <service
            android:name="com.taptrack.tcmptappy.tappy.ble.service.TappyBleCommunicationsService"
            android:process=":tcmpcomm"
            android:exported="false" />
```
Note that the communication service is designed to run in a separate process from the application. If you wish to run it in the same process, you can do that as well, although it may cause some UI jank.
