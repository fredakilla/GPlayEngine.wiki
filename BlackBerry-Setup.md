This page explains how to setup the BlackBerry Native SDK in order to compile gameplay for BlackBerry 10 and/or BlackBerry PlayBook.

Read the official [BlackBerry Native SDK Getting Started Guide](http://developer.blackberry.com/native/documentation/bb10/getting_started.html) if you get stuck.

## Install the Cross-platform Dependencies

If you are building from the 'next' branch, you will have to download the dependencies separately. 

* [Installing the Cross platform Dependencies](Installing-the-Cross-platform-Dependencies)

## Download the SDK

Available for [Windows](http://developer.blackberry.com/native/download/?os=windows#blackberry10), [Mac](http://developer.blackberry.com/native/download/?os=mac#blackberry10) and [Linux](http://developer.blackberry.com/native/download/?os=linux#blackberry10).

### For BlackBerry 10: Install the BlackBerry 10 Native SDK
* [Download BlackBerry 10 Native SDK](http://developer.blackberry.com/native/download/)
* (Optional) Download the BlackBerry 10 Simulator

### For PlayBook: Install the BlackBerry PlayBook Native SDK 2.1
* [Download BlackBerry Native SDK 2.1](http://developer.blackberry.com/native/download/#playbook)
* (Optional) Download the BlackBerry Tablet Simulator 2.1

## Get code signing keys and debug tokens
Before you can deploy your game onto a device, you need to get signing keys. 

* Read the [Getting Started Guide](http://developer.blackberry.com/native/documentation/bb10/getting_started.html) for the full instructions. 
* Request signing keys using the [BlackBerry Keys Order Form](https://www.blackberry.com/SignedKeys/codesigning.html).

Signing keys are not required to deploy to the simulator.

## Run the Momentics IDE
Import the gameplay projects: 
* `File > Import > Import Existing Projects`
* `Browse...`
* Choose the base gameplay directory
* Select all of the gameplay projects
* Do not select `Copy projects into workspace`
* `Finish`

## Set the Build Configuration (if using the simulator)

### For a device
To compile for a device, leave the Build Configuration at "Device-Debug". (Should be the default).

### For the simulator

To compile for the simulator, set the Build Configuration to "Simulator" for each project.

`Project > Build Configurations > Set Active > Simulator`

## Build

`Project > Build All`

## Enable Development Mode

### For a device
On your device: `Settings > Security > Development Mode > Use Development Mode`

### For the simulator
The simulator should be in development mode by default.

## Set up the SDK and connect to your device or simulator

Run the BlackBerry Deployment Setup Wizard in Momentics

`Window > Preferences > BlackBerry > BlackBerry Deployment Setup Wizard`

If you get stuck, read [Set up the SDK and connect to your device or simulator](http://developer.blackberry.com/native/documentation/bb10/com.qnx.doc.native_sdk.quickstart/topic/set_up_your_environment.html) in the Getting Started Guide.

## Running a sample

Right click the sample you want to run.

`Run As > BlackBerry C/C++ Application`