## Install the External Dependencies
Before you get started you will have to download the dependencies separately:
* [Installing External Dependencies](Installing-External-Dependencies)

## Install Qt 5.5 (includes QtCreator)
Download and install the latest Qt 5.5 64-bit for Linux, MacOSX or Windows that comes with QtCreator:
* [Qt 5.5 + QtCreator](https://www.qt.io/download-open-source/)
* Install to the default directory or ~/Qt

**Note:** Qt 5.5 on Windows only supports up to VS 2013. GamePlay is now using VS 2015. Therefore if you really want to use QtCreator on Windows you will need to build Qt 5.5.1 from source and configured with -OpenGL and create your own custom vs2015 mkspec by copying the vs2013 and changing for vs2015.

## Open and Configure (gameplay)

* Open gameplay/gameplay.pro
* Under "Configure Project" tab select "Desktop Qt 5.5 xxx 64bit" and expand "Details" section.
* Change the enormous default user based build paths for Debug and Release to:
```
Debug = "Debug"
Release ="Release"
```

## Open and Configure (sample-browser)

* Open samples/browser/sample-browser.pro
* Under "Configure Project" tab select "Desktop Qt 5.5 xxx 64bit" and expand "Details" section.
* Change the enormous default user based build paths for Debug and Release to:
```
Debug = "Debug"
Release ="Release"
```
## Build and Run

* Build gameplay and sample-browser projects
* To run the sample-browser, select the sample-browser project
* Select the "Projects" section on the left to edit the project properties.
* Chagne the run settings under the Desktop Qt 5.5 xxx 64bit kit by changing to the Run sub-section tab.
* Change the working directory to:
```
%{buildDir}/..
```

## Debugging

* Linux and MacOSX should be setup to Debug without any additional software.
* On Windows you need to install the additional "Standalone Debugging Tools for Windows (WinDbg)"
https://msdn.microsoft.com/en-us/windows/hardware/hh852365






