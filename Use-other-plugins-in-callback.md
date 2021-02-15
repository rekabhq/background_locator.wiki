# Use other plugins in callback
# Android
>  By [Marcelo Henrique Neppel](https://github.com/marceloneppel).

The idea is to register the plugins manually.
1) Create Application file for your android project

```kotlin
class Application : FlutterApplication(), PluginRegistrantCallback {
    override fun onCreate() {
        super.onCreate()
        IsolateHolderService.setPluginRegistrant(this)
        FlutterMain.startInitialization(this)
    }
    
    override fun registerWith(registry: PluginRegistry?) {
        if (!registry!!.hasPlugin("io.flutter.plugins.pathprovider")) {
            PathProviderPlugin.registerWith(registry!!.registrarFor("io.flutter.plugins.pathprovider"))
        }
    }
}
```

2) Register your Application class in manifest

```xml
<application
        android:name=".Application"
```

3) Now you can use this plugin in you main dart code:
```dart
static void callback(LocationDto locationDto) async {
  print('location in dart: ${locationDto.toString()}');
  final SendPort send = IsolateNameServer.lookupPortByName(_isolateName);
  send?.send(locationDto);
  //the '?' check if send is null before executing it

  final file = await _getTempLogFile();
  await file.writeAsString(locationDto.toString(), mode: FileMode.append);
}
```

# iOS

in `AppDelagate.swift` add this lines to `didFinishLaunchingWithOptions`:

```swift
if !hasPlugin("io.flutter.plugins.pathprovider") {
    FLTPathProviderPlugin
        .register(with: registrar(forPlugin: "io.flutter.plugins.pathprovider"))
}
```

The method should look something like this:
```swift
override func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication
            .LaunchOptionsKey: Any]?
    ) -> Bool {
        GeneratedPluginRegistrant.register(with: self)
        BackgroundLocatorPlugin.setPluginRegistrantCallback(registerPlugins)

        registerOtherPlugins()

        return super
            .application(application,
                         didFinishLaunchingWithOptions: launchOptions)
    }

    func registerOtherPlugins() {
        if !hasPlugin("io.flutter.plugins.pathprovider") {
            FLTPathProviderPlugin
                .register(with: registrar(forPlugin: "io.flutter.plugins.pathprovider"))
        }
    }
```

