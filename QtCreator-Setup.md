## Overview
**QtCreator** is supported to build the engine and samples projects on **Linux** and **Windows** platforms.

Note that Qt project files are always up-to-date (comparing to cmake that are updated less frequently) during dev as QtCreator is used as main IDE to develop GPlayEngine and samples.

## Build thirdparty libraries using cmake
Thirdparty libraries are external dependencies that need to be built using cmake before using QtCreator.  
See : [[Compiling framework]]

## Install Qt 5.8 (includes QtCreator)
Download and install the latest Qt 5.8 64-bit for Linux, MacOS or Windows that comes with QtCreator:
* [Qt 5.8 + QtCreator](https://www.qt.io/download-open-source/)
* Install to the default directory or ~/Qt

## Open and Configure

* Open GPlay3D/gplay-all.pro
* Under "Configure Project" tab select "Desktop Qt 5.8.0 xxx 64bit" and expand "Details" section.
* Change the enormous default user based build paths for Debug and Release to:
```
Debug = "Debug"
Release ="Release"
```

## Build and Run

* Build all (this will build GPlay library and samples)
* To run the samples, select and run.

## Debugging

* Linux and MacOS should be setup to Debug without any additional software.
* Windows needs to install the additional "Standalone Debugging Tools for Windows (WinDbg)"
https://msdn.microsoft.com/en-us/windows/hardware/hh852365
