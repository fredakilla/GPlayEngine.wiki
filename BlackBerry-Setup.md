This page explains how to setup the BlackBerry Native SDK in order to compile gameplay for BlackBerry.

Read the official [BlackBerry Native SDK Getting Started Guide](http://developer.blackberry.com/native/documentation/core/getting_started.html) if you get stuck.

## Install External Dependencies

Before you get started you will have to download the dependencies separately. 

* [Installing External Dependencies](Installing-External-Dependencies)

## Download the BlackBerry Native SDK

Available for [Windows](http://developer.blackberry.com/native/download/?os=windows#blackberry10), [Mac](http://developer.blackberry.com/native/download/?os=mac#blackberry10) and [Linux](http://developer.blackberry.com/native/download/?os=linux#blackberry10).

### Install the BlackBerry 10.2 Native SDK
* [Download BlackBerry 10 Native SDK](http://developer.blackberry.com/native/downloads/)
* (Optional) Download the BlackBerry 10 Simulator

## Get code signing keys and debug tokens
Before you can deploy your game onto a device, you need to get signing keys. 

* Read how to [sign and publish your app](http://developer.blackberry.com/native/documentation/core/com.qnx.doc.native_sdk.quickstart/topic/sign_and_publish_your_app.html) in the [Getting Started Guide](http://developer.blackberry.com/native/documentation/core/getting_started.html) for the full instructions. 

## Run the Momentics IDE
Import the gameplay projects: 
* `File > Import > Import Existing Projects`
* `Browse...`
* Choose the base gameplay directory
* Select all of the gameplay projects
* Do **not** select `Copy projects into workspace`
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