## Install the External Dependencies
Before you get started you will have to download the dependencies separately:
* [Installing External Dependencies](Installing-External-Dependencies)

## Install Eclipse IDE for C/C++
[Download Eclipse](https://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/junosr2)

## Create Workspace

Create your Eclipse workspace one level above the GamePlay codebase
`Ex. /home/seanpaultaylor/code`

## Setup for Linux

### Install Linux Dependencies

```bash
sudo apt-get install build-essential gcc cmake libglu1-mesa-dev libogg-dev libopenal-dev libgtk2.0-dev curl libpcrecpp0:i386 lib32z1-dev
./install.sh
```

## Setup for Android/BlackBerry

### Install the Android SDK
1. [Download and install the Android SDK](http://developer.android.com/sdk/index.html).
1. Make sure `<android-sdk-path>/tools` and `<android-sdk-path>/platform-tools` are added to [PATH](http://en.wikipedia.org/wiki/PATH_%28variable%29).

### Install the Android NDK
1. [Download and install the Android NDK](http://developer.android.com/tools/sdk/ndk/index.html).
1. Make sure `<android-ndk-path>` is added to [PATH](http://en.wikipedia.org/wiki/PATH_%28variable%29).

### Install Apache Ant
1. [Download and install Apache Ant](http://ant.apache.org/manual/install.html).
1. Make sure `<ant-path>/bin` is added the [PATH](http://en.wikipedia.org/wiki/PATH_%28variable%29).

### Install Android plugins for Eclipse


