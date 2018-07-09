## Overview
**QtCreator** is supported to build the engine and samples on **Linux** and **Windows** platforms.

## Build thirdparty libraries using cmake
Before compiling the engine with QtCreator, it's necessary to build the third-party dependencies using cmake.
See : [[Compiling framework]] and follow cmake instructions for third-party.

## Install Qt 5.xx (includes QtCreator)
Download and install the latest Qt 5.xx 64-bit for Linux, MacOS or Windows that comes with QtCreator:
* [Qt 5.xx + QtCreator](https://www.qt.io/download-open-source/)
* Install to the default directory or ~/Qt

## Open and Configure
* Open GPlayEngine/gplay-all.pro
* Under "Configure Project" tab select "Desktop Qt 5.X.X xxx 64bit" and expand "Details" section.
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
