# Restart service on device reboot (Android only)

1) Add the boot receive permission to `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>
```    

2) Register `BootBroadcastReceiver` inside `application` tag:

```xml
<application
...
...
...

    <receiver android:name="rekab.app.background_locator.BootBroadcastReceiver"
            android:enabled="true">
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED"/>
            </intent-filter>
        </receiver>
...
...
...
</application>

```