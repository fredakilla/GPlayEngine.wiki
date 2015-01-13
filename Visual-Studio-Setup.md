## Install External Dependencies
Before you get started you will have to download the dependencies separately:
* [Installing External Dependencies](Installing-External-Dependencies)

## Install Visual Studio 2013
- [Install Visual Studio Express 2013 for Windows Desktop](http://www.microsoft.com/visualstudio/eng/downloads#d-2013-express)

## Install Windows SDK 8.1 (for Windows 7, 8+, 10)
- [Install Windows SDK for Windows 8.1]
(http://msdn.microsoft.com/en-us/windows/desktop/bg162891.aspx)

## Building
- Open `gameplay.sln`
- `Build > Build Solution` (F7)

## Running a sample
- Right click the sample you want to run
- `Set as StartUp Project`
- `Debug > Start Debugging` (F5)

***

## Troubleshooting

<img align="right" src="https://raw.github.com/wiki/gameplay3d/GamePlay/img/setup/StartUpProject.png" alt="Set as StartUp Project" />

### Unable to start program

`Unable to start program 'C:\Git\gaming\GamePlay\windows\x86\Release\gameplay.lib'`

This error occurs when the gameplay library is set as the StartUp Project.

To fix this, right click on one of the application projects like `sample-browser` and choose `Set as StartUp Project`.

### Cannot open include file: 'btBulletDynamicsCommon.h'

Make sure you install the external dependencies by running `install.bat`.

```bash
base.h(123): fatal error C1083: Cannot open include file: 'btBulletDynamicsCommon.h': No such file or directory
```

### Assertion failure when I run an exe directly but it works in Visual Studio

If you are running the exe from the Debug or Release directory then your game probably can't find your resource files. Each Visual Studio project has a "Working Directory" property (`Project -> Properties -> Debugging`), which is usually set to the base directory of your project `$(ProjectDir)`. An easy solution would be to copy your exe to your base directory. 

For example: Copy `GamePlay\samples\mesh\Debug\sample-mesh.exe` to `GamePlay\samples\mesh\`