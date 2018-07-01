GPlayEngine use **CMake** as main build system.  
**QtCreator** is also used as alternative or complement to build the engine library, tools and samples.

## Install submodules dependencies

Some external dependency libraries are registered as submodules, you need to install them before compiling.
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
</tr>The thirdparty dependencies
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

## Creating new projects

- [Tutorial: Creating a new project](Creating-a-new-project)