## Install Windows (64-bit)
- Windows 7
- Windows 8.1
- Windows 10

## Install Visual Studio 2015
- [Install Visual Studio 2015 Community](https://www.visualstudio.com/downloads/download-visual-studio-vs)


## Install GPlay3D External Dependencies

See: [Installing external dependencies](https://github.com/fredakilla/GPlay3D/wiki/Installing-External-Dependencies)

## Generate project
Run the following from the top-level directory of your GPlay3D repository:
```
cd GPlay3D
mkdir BUILD
cd BUILD
cmake -G "Visual Studio 14 Win64" -D CMAKE_BUILD_TYPE=Debug ..
```

## Building

```
Go to the BUILD directory.
Open GPlay3D.sln.
Build Solution.
```

## Running a sample
- Right click the sample you want to run
- `Set as StartUp Project`
- `Debug > Start Debugging` (F5)