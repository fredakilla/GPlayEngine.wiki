* Install Windows 7, 8.1, 10
* Install Visual Studio 2015 Community
* Install latest version of Active Perl
* Install latest version of Active Python
* Install latest version of Git
* Install latest Qt Creator to C:\Qt\qt-creator
* Run the following script:

`CALL "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat" amd64`

`cd C:\Qt`

`SET PATH=C:\Perl64\bin;C:\Python\Python35;C:\Program Files\Git\bin;%PATH%`

`git clone https://code.qt.io/qt/qt5.git`

`cd Qt5`

`SET QT_SOURCE=C:\Qt\Qt5`

`SET PATH=%QT_SOURCE%\qtbase\bin;%QT_SOURCE%\gnuwin32\bin;%PATH%`

`SET QMAKESPEC=win32-msvc2015`

`perl init-repository`

`configure -developer-build -opensource -nomake examples -nomake tests -opengl desktop`

`nmake`

* Add the following to your system environment variables:

`QTDIR = C:\Qt\qt5\qtbase`

`QT_QPA_PLATFORM_PLUGIN_PATH = %QTDIR%\plugins\platforms\`

* Run QtCreator.ext and add your Qt 5.6 Kit.