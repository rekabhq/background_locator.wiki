# How to use it

> See the best practices here : [Example app](https://github.com/rekab-app/background_locator/tree/master/example)

The plugin registers a `static callback` for getting updates even when app is terminated.
To use other plugins like `path_proveider` in this `callback` follow the steps in (link)

To update UI you I use Isolate.

> More info on Isolate : [Isolates and Event Loops - Flutter in Focus](https://www.youtube.com/watch?v=vl_AaCgudcY)


1) Initialize plugin:
```dart
static const String _isolateName = "LocatorIsolate";
ReceivePort port = ReceivePort();

@override
  void initState() {
    super.initState();

    IsolateNameServer.registerPortWithName(port.sendPort, _isolateName);
    port.listen((dynamic data) {
      // do something with data
    });
    initPlatformState();
  }
  
Future<void> initPlatformState() async {
    await BackgroundLocator.initialize();
}
```

2) Create the callback function, Also the notification callback if you need it:
```dart
static void callback(LocationDto locationDto) async {
    final SendPort send = IsolateNameServer.lookupPortByName(_isolateName);
    send?.send(locationDto);
  }

//Optional
static void notificationCallback() {
    print('User clicked on the notification');
  }
```

3) Start the location service :

**Note:** Before starting the plugin make sure to have the necessary permissions. See example code for more detail.

```dart
//Somewhere in your code
startLocationService();

void startLocationService(){
    BackgroundLocator.registerLocationUpdate(
        callback,
        //optional
        androidNotificationCallback: notificationCallback,
        settings: LocationSettings(
            //Scroll down to see the different options
            notificationTitle: "Start Location Tracking example",
            notificationMsg: "Track location in background exapmle",
            wakeLockTime: 20,
            autoStop: false,
            interval: 1
        ),
    );
}
```


> More detail on [LocationSettings](https://github.com/rekab-app/background_locator/wiki/LocationSettings-options)


3) Unregister the service when you are done:
```dart
@override
void dispose() {
    IsolateNameServer.removePortNameMapping(_isolateName);
    BackgroundLocator.unRegisterLocationUpdate();
    super.dispose();
}
```