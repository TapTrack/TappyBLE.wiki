This tutorial covers direct use of the TappyBleCommunicationsService. This method of working with the TappyBLE SDK affords the greatest flexibility, but is fairly complicated to implement. As such, it is suggested to check to make sure that you cannot modify the [[Simple Tappy Manager|Simple-Tappy-Manager]] to fit your needs before continuing. This tutorial assumes you are familiar with Services, multi-threaded programming, and interprocess communication via AIDL, so it is advisable to familiarize yourself with those topics before proceeding.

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

# Communicating with the Service
First it is important to remember that communications received over AIDL will come in on arbitrary threads. Therefore, it is important to either use a Handler to move all of your communications onto a common thread (often the main thread) or make sure all execution kicked off by data coming in over AIDL is thread-safe. There are three important .aidl files defined in the project:

`IBLETappyMessageCallback.aidl`

```aidl
// IBleTappyMessageCallback.aidl
package com.taptrack.tcmptappy.tappy.ble.service;

import com.taptrack.tcmptappy.tappy.ble.ParcelableTappyBleDeviceDefinition;

interface IBleTappyMessageCallback {
    oneway void onMessageReceived(in ParcelableTappyBleDeviceDefinition device, in byte[] message);
}
```

`IBleTappyStatusCallback.aidl`

```aidl
// IBleTappyStatusCallback.aidl
package com.taptrack.tcmptappy.tappy.ble.service;

import com.taptrack.tcmptappy.tappy.ble.ParcelableTappyBleDeviceDefinition;

interface IBleTappyStatusCallback {
    oneway void onTappyBleStatus(in ParcelableTappyBleDeviceDefinition device, int status);
}
```

`IBleTappyServiceIPC.aidl`

```aidl
// IBleTappyServiceIPC.aidl
package com.taptrack.tcmptappy.tappy.ble.service;

import com.taptrack.tcmptappy.tappy.ble.ParcelableTappyBleDeviceDefinition;
import com.taptrack.tcmptappy.tappy.ble.service.IBleTappyMessageCallback;
import com.taptrack.tcmptappy.tappy.ble.service.IBleTappyStatusCallback;

interface IBleTappyServiceIPC {
    oneway void sendMessage(in ParcelableTappyBleDeviceDefinition definition, in byte[] message);
    oneway void broadcastMessage(in byte[] message);
    oneway void setMessageReceivedCallback(IBleTappyMessageCallback callback);
    oneway void unregisterMessageReceivedCallback();
    oneway void setUnparsableMessageReceivedCallback(IBleTappyMessageCallback callback);
    oneway void unregisterUnparsableMessageReceivedCallback();

    //using this name due to aidl limitations on overloading
    int getTappyStatusSync(in ParcelableTappyBleDeviceDefinition definition);
    oneway void getTappyStatus(in ParcelableTappyBleDeviceDefinition definition, IBleTappyStatusCallback cb);
    oneway void setOnTappyStatusChangedListener(IBleTappyStatusCallback cb);
    oneway void unregisterOnTappyStatusChangedListener();

    oneway void setConnectedDevices(in List<ParcelableTappyBleDeviceDefinition> devices);

    oneway void connectDevice(in ParcelableTappyBleDeviceDefinition definition);
    oneway void disconnectDevice(in ParcelableTappyBleDeviceDefinition definition);
    oneway void disconnectAll();

    oneway void close();
}
```