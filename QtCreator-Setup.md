## Install Linux Dependencies

```bash
sudo apt-get install build-essential gcc cmake libglu1-mesa-dev libogg-dev libopenal-dev libgtk2.0-dev curl libpcrecpp0:i386 lib32z1-dev
```

## Install the External Dependencies
Before you get started you will have to download the dependencies separately:
* [Installing External Dependencies](Installing-External-Dependencies)

## Install QT 5.3 + QtCreator
Download and install the latest Qt 5.3.x that comes with QtCreator:
* [http://qt-project.org/downloads](Qt 5.3 + QtCreator)
* Install to the default directory of ~/Qt

## Open Project and Configure Build Settings (for gameplay)

* Open gameplay/gameplay.pro
* Under "Configure Project" select "Desktop Qt 5.3 GCC 64bit" exand and change the build paths for Debug and Release:

From:
/home/<username>/<path>/GamePlay/build-gameplay-Desktop_Qt_5_3_GCC_64bit-Debug
To:
Debug

From:
/home/<username>/<path>/GamePlay/build-gameplay-Desktop_Qt_5_3_GCC_64bit-Release
To:
Release









