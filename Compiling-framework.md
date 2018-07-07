Compiling framework consists to build :
- Third-party libraries (amalgamated to a single GPlay-deps static library)
- GPlay engine library (GPlay static library)
- Samples
- Tools

Cmake is necessary to build third-party libraries but by default it build the entire framework.  

QtCreator can be used as alternative to build the engine, samples and tools. But you need to use cmake before, to build thirdparty libraries.

## Install submodules dependencies

Some thirdparty libraries are registered as submodules, you need to install them before compiling.
```
git submodule init
git submodule update
```

## Setup instructions

Listed below are the basic setup instructions for downloading and installing the supported  platform and development environments for gameplay.
* [[CMake|CMake-Linux-Setup]] (Linux)
* [[CMake|CMake-Windows-Setup]] (Windows)
* [[QtCreator|QtCreator-Setup]] (Linux, Windows, MacOS)
* [[Xcode|Xcode-Setup]] (MacOS, iOS)
* [[Android NDK|Android-NDK-Setup]] (Android)

## Project repository

Included in the project repository are the following notable folder and files: 

<table>
<tr>
  <th align="left">Folder/Files</th>
  <th align="left">Description</th>
</tr>
<tr>
  <td>/thirdparty</td>
  <td>External dependency libraries</td>
</tr>
<tr>
  <td>/res</td>
  <td>The resources data folder</td>
</tr>
<tr>
  <td>/src</td>
  <td>The gplay3d library sources</td>
</tr>
<tr>
  <td>/samples</td>
  <td>Game samples</td>
</tr>
<tr>
  <td>/tools</td>
  <td>Content authoring encoder and lua binding generator</td>
</tr>
</table>

## Output directory

Cmake will create and populate the output directory, this directory is organized as follow: 

<table>
<tr>
  <th align="left">Folder</th>
  <th align="left">Description</th>
</tr>
<tr>
  <td>/bin</td>
  <td>The output directory for samples binaries</td>
</tr>
<tr>
  <td>/include</td>
  <td>The GPlayEngine include directory that contains engine headers to add to your project</td>
</tr>
<tr>
  <td>/lib</td>
  <td>Contains the GPlay and GPlay-deps libraries to link to your projects</td>
</tr>
</table>

