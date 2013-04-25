Before attempting to build GamePlay, you will need to install
the external dependencies using the scripts provided in the
top-level directory of the GamePlay repository, as follows:

### Installing on Windows
To install the dependencies on Windows, run the following
from the top-level directory of your GamePlay repository:

    install.bat

### Installing on Mac
To install the dependencies on Mac, run the following
from the top-level directory of your GamePlay repository:

    ./install.sh

### Installing on Linux
See [Linux Setup](Linux-Setup).

### Details
These scripts will create 2 new folders called `bin` and `external-deps`.
The scripts use HTTP to download a ZIP archive and extract the contents
into the appropriate folders.

At the time of writing, these scripts exist in the `next` branch only and
will get merged into `master` with the upcoming release.
By default, the script downloads the ZIP archive for the current branch
(`next`). To override this, specify the branch name argument as follows.
On Windows:

    install.bat branchname

On Mac and Linux:

    ./install.sh branchname
