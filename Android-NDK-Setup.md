This page explains how to compile gameplay for Android devices on Windows 7.

## Install the External Dependencies
Before you get started you will have to download the dependencies separately:
* [Installing External Dependencies](Installing-External-Dependencies)

## Install Tools

### Install the Android SDK
1. [Download and install the Android SDK](http://developer.android.com/sdk/index.html).
1. Make sure `<android-sdk-path>/tools` and `<android-sdk-path>/platform-tools` are added to [PATH](http://en.wikipedia.org/wiki/PATH_%28variable%29).

### Install the Android NDK
1. [Download and install the Android NDK](http://developer.android.com/tools/sdk/ndk/index.html).
1. Make sure `<android-ndk-path>` is added to [PATH](http://en.wikipedia.org/wiki/PATH_%28variable%29).

### Install Apache Ant
1. [Download and install Apache Ant](http://ant.apache.org/manual/install.html).
1. Make sure `<ant-path>/bin` is added the [PATH](http://en.wikipedia.org/wiki/PATH_%28variable%29).

### Building Library and Samples

1. Change to the android directory for the sample you want to build:
`cd samples/browser/android`
1. Run the following command: 

```
    ant debug
```

## Packaging/Installing a sample game

Make sure developer mode is enabled and USB debugging is turned on.

1. Change directory to:

`< cd samples/browser/android`

1. Install the app: 

`ant debug install`

## Troubleshooting

### Device not detected
If `ant debug install` does not work, ensure your device is being detected properly by running `adb devices`. If no devices are reported, try downloading the correct USB drivers from you phone manufacturer's website. ([OEM Drivers](http://developer.android.com/tools/extras/oem-usb.html#Drivers))

<a name="Debugging"></a>
### Debugging
Use `logcat` to capture the log file from the device.

```
adb logcat -d > logcat.txt
```

If your program crashed then the log file will contain the stack trace without symbols. Use `ndk-stack` to make the stack trace readable.

`-sym` points to the directory that contains the symbols while `-dump` points to the log file.

```html
ndk-stack -sym C:\Git\gaming\GamePlay\samples\sample-mesh\android\obj\local\armeabi -dump d:\logcat.txt
```

<a name="How_to_build_in_ARM_mode"></a>
## How to build in ARM mode (instead of thumb mode)

- Open `Android.mk` in [`gameplay/android/jni/Android.mk`](https://github.com/blackberry/GamePlay/blob/master/gameplay/android/jni/Android.mk)
- Open `Android.mk` in each of the games you want to compile in ARM mode. 
    
    (Example: [`gameplay-samples/sample00-mesh/android/jni/Android.mk`](https://github.com/blackberry/GamePlay/blob/master/samples/sample-mesh/android/jni/Android.mk))
- Below `LOCAL_STATIC_LIBRARIES`, add the following line:
    ```
    LOCAL_ARM_MODE := arm
    ```

Note: You will have to re-run android.bat update (....) to update the build settings. ([More information](http://www.gameplay3d.org/forums/viewtopic.php?f=7&t=464))