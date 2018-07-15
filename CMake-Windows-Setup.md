## Install Windows (64-bit)
- Windows 7
- Windows 8.1
- Windows 10

## Install Visual Studio 2015
- [Install Visual Studio 2015 Community](https://www.visualstudio.com/downloads/download-visual-studio-vs)

## Install submodules dependencies
Some thirdparty libraries are registered as submodules, you need to install them before compiling.
In GPlayEngine root directory, open git bash and:
```
git submodule init
git submodule update
```

## First step  : Building third-party libraries
Third-party libraries are built independently of GPlayEngine and must be builded before anything.   
This step is also necessary to prepare output directories.   
Open a terminal and run the following from the top-level directory of your GPlayEngine repository:

Generate project
```
cd thirdparty
mkdir BUILD
cd BUILD
cmake -G "Visual Studio 14 Win64" -D CMAKE_BUILD_TYPE=Debug ..
```

Build third-party
``` 
# using command line
cmake --build . --config Debug

# or using visual studio editor
Go to the thirdparty/BUILD directory
Open gplay-thirdparty.sln
Build Solution
```


## Second step : Building GPlayEngine library and samples
Run the following from the top-level directory of your GPlayEngine repository:
```
mkdir BUILD
cd BUILD
cmake -G "Visual Studio 14 Win64" -D CMAKE_BUILD_TYPE=Debug ..
```

Build engine and samples
``` 
# using command line
cmake --build . --config Debug

# or using visual studio editor
Go to the BUILD directory
Open GPlayEngine.sln
Build Solution
```

## Running a sample
Samples binaries need the game ressources at the same directory level
- Samples binaries are generated into output/bin directory
- Copy res directory into output/bin
- Copy thirdparty/BUILD/lib/Debug/OpenAL32.dll into output/bin