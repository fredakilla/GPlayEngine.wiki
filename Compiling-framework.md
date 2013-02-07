To build the gameplay library, tools, and samples as well as write your own games, you will have to install and use the platform specific tools listed below. These are the supported development environments for each specific operating system as a target platform.

<table width="90%">
<tr>
  <th align="left" width="33%">Desktop OS</th>
  <th align="left" width="33%">Tool</th>
  <th align="left">Development environment</th>
</tr>
<tr>
  <td>Microsoft Windows 7</td>
  <td>Visual Studio 2010</td>
  <td>Windows 7</td>
</tr>
<tr>
  <td>Apple MacOS X</td>
  <td>Xcode 4</td>
  <td>MacOS X</td>
</tr>
<tr>
  <td>Linux Ubuntu 12</td>
  <td>CMake</td>
  <td>Linux Ubuntu 12</td>
</tr>
</table>

<table width="90%">
<tr>
  <th align="left" width="33%">Mobile OS</th>
  <th align="left" width="33%">Tool</th>
  <th align="left">Development environment</th>
</tr>
<tr>
  <td>BlackBerry 10 and PlayBook</td>
  <td>BlackBerry Native SDK</td>
  <td>Windows 7, MacOS X, Linux Ubuntu 12</td>
</tr>
<tr>
  <td>Android 2.3+</td>
  <td>Android NDK 8</td>
  <td>Windows 7, MacOS X</td>
</tr>
<tr>
  <td>iOS 5+</td>
  <td>Xcode 4</td>
  <td>MacOS X</td>
</tr>
</table>

## Project repository

Included in the project repository are the following notable folder and files: 

<table>
<tr>
  <th align="left">Folder/Files</th>
  <th align="left">Description</th>
</tr>
<tr>
  <td>/bin</td>
  <td>Precompiled binary tools</td>
</tr>
<tr>
  <td>/external-deps</td>
  <td>External dependency libraries</td>
</tr>
<tr>
  <td>/gameplay</td>
  <td>The gameplay library</td>
</tr>
<tr>
  <td>/gameplay-api</td>
  <td>Doxygen API Reference</td>
</tr>
<tr>
  <td>/gameplay-encoder</td>
  <td>Game asset/content encoding tool</td>
</tr>
<tr>
  <td>/gameplay-luagen</td>
  <td>Lua script bindings generator tool</td>
</tr>
<tr>
  <td>/gameplay-samples</td>
  <td>Game samples</td>
</tr>
<tr>
  <td>/gameplay-tests</td>
  <td>Framework tests</td>
</tr>
<tr>
  <td>/gameplay-template</td>
  <td>Game samples template project files</td>
</tr>
<tr>
  <td>gameplay.xcworkspace</td>
  <td>Xcode workspace</td>
</tr>
<tr>
  <td>gameplay.sln</td>
  <td>Microsoft Visual Studio solution</td>
</tr>
<tr>
  <td>gameplay-newproject.bat/.sh</td>
  <td>New cross-platform project script</td>
</tr>
</table>

## Getting started on desktop

The quickest way to get started using the gameplay framework and tools is to simply start working in one of the desktop environments. 

You could use:

- Microsoft Visual Studio 2010 Express or Professional on a Windows 7
- Xcode on Apple MacOS X

Just open either `gameplay.sln` or `gameplay.xcworkspace`.These solutions/workspaces are set up by default to build all the projects needed and to run the samples you have selected as active.

## Game samples

The gameplay-docs folder contains additional tutorial documentation for our gameplay-samples. These are intended to go into more detail for designing and coding games written using the framework. They all have a good starting point but have intentionally been left incomplete. This gives you the opportunity to change the samples, and complete them to make them more fun to interact and play with. They provide good building blocks and are a basis for you to explore various features in the framework. You can utilize code snippets from the samples to help speed up the development cycle in your own games.

## API reference

- [API Reference](http://blackberry.github.com/GamePlay/api/index.html)

We firmly believe in making a very intuitive set of APIs that are as straight-forward and as consistent as possible. However, all of the classes in the framework have been well documented with Doxygen formatting. The classes will be updated and improved iteratively throughout each release. This is to help you learn about what classes or sets of functions can be used and the recommended practices in using them.

You should consider reading the latest versions of the API reference from the pre-generated HTML Doxygen API documentation in the gameplay-api folder. This will give you a deeper understanding of the C++ gameplay framework.

## Getting started on mobile

Now that you are up and running on one of the desktop environments, we recommend you take this seriously and go mobile! In today's mobile game market, cross-platform development is a reality. It is quite simple and easy to use the gameplay framework to target a wider device audience. Start by downloading the native development kit for one of the various supported mobile operating system targets or set them all up.

## Setup instructions

Listed below are the basic setup instructions for downloading and installing the supported  platform and development environments for gameplay.

* [BlackBerry Native SDK](https://github.com/blackberry/GamePlay/wiki/BlackBerry-Setup) (BlackBerry 10 and PlayBook)
* [Visual Studio 2010](https://github.com/blackberry/GamePlay/wiki/Visual-Studio-Setup) (Windows 7)
* [Apple Xcode 4](https://github.com/blackberry/GamePlay/wiki/Apple-Xcode-Setup) (MacOS X, iOS)
* [Android NDK](https://github.com/blackberry/GamePlay/wiki/Android-NDK-Setup) (Android)
* [Linux](https://github.com/blackberry/GamePlay/wiki/Linux-Setup) (Ubuntu 12)

## Mobile platform considerations

Ensure that you test early on the physical devices. Depending on the type of game you want to write and on your design ideas, you'll want to get some idea of what type of performance you'll get with the game plan and prototypes you are working towards. Be careful and do not to rely on desktop and mobile simulators as an indicator of performance or mobile device capabilities.

## Creating new projects

- [Tutorial: Creating a new project](Creating-a-new-project)