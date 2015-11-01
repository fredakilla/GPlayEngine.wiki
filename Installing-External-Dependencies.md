Before attempting to build GamePlay, you will need to install
the external dependencies using the scripts provided in the
top-level directory of the GamePlay repository, as follows:

### Installing on Windows
Run the following command-line from the top-level directory of your GamePlay repository:

    install.bat

### MacOS X and Linux
Run the following command-line from the top-level directory of your GamePlay repository:

    ./install.sh

This script requires curl on Linux and MacOS X. Ensure you have installed first.

### Source

The install scripts pull down a zip archive with all the precompiled third-party libraries required.
However, if you think you need to compile the source for some variation, it can be created by compiling the http://github.com/gameplay3d/GamePlay-deps project.