## This tutorial describes how to run your first Android application using the Eclipse IDE.

Prerequisites for this guide are HowTo:
* [Build a Java Application (in Eclipse)](https://github.com/the-mac/Tool-Kit/wiki/Java-(Eclipse)---How-To)

In this guide, you will be covering the following topics:
* [Set Up Eclipse Environment for Android](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo#1-set-up-eclipse-environment-for-android)
* [Import sample project from Android SDK](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo#2-import-api-demos-sample-project-from-android-sdk)
* [Run sample implementation on Emulator](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo#3-run-sample-implementation-on-emulator)
* [Run sample implementation on Actual Device](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo#4-run-sample-implementation-on-actual-device)

Note: If you have eclipse with the Android Plugin already you can skip to section 2, where there is a supplementary video that shows how to use Android Eclipse in action. 

The guide concludes with running the Android sample source code from section 2 on a hardware device.

## 1 Set Up Eclipse Environment for Android

### 1.1 Follow HowTo [Build a Java Application (in Eclipse)](https://github.com/the-mac/Tool-Kit/wiki/Java-(Eclipse)---How-To)
Note: With this guide you can learn the basics of how to work with Eclipse projects and some of its nifty features. 

The most relevant section is [#1 Download, Extract and Open an Eclipse Version](https://github.com/cdm2012/Hello-World/wiki/Hello-Java#1-download-extract-and-open-an-eclipse-version), and the remaining sections help to familiarize with eclipse.

### 1.2 Add Android Plugin

To add the ADT plugin to Eclipse:

* Start Eclipse, then select Help > Install New Software.

* Click Add, in the top-right corner.

* In the Add Repository dialog that appears, enter "ADT Plugin" for the Name and the following URL for the 

URL:

`https://dl-ssl.google.com/android/eclipse/`

Note: The Android Developer Tools update site requires a secure connection. Make sure the update site URL you enter starts with HTTPS.
Click OK.

* In the Available Software dialog, select the checkbox next to Developer Tools and click Next.

* In the next window, you'll see a list of the tools to be downloaded. Click Next.

* Read and accept the license agreements, then click Finish.

If you get a security warning saying that the authenticity or validity of the software can't be established, click OK.

* When the installation completes, restart Eclipse.

Note: Check out [Installing the Eclipse Plugin](http://developer.android.com/sdk/installing/installing-adt.html) for more detail on this configuration process (or for troubleshooting).


## 2 Import API Demos Sample project from Android SDK

### 2.0 Download API Demos Sample from Android 2.3 SDK

The image below is a video that provides an example of how to import an Android SDK sample. 
(CTRL + Click to open video in a new window or tab).

<a href="http://www.youtube.com/watch?feature=player_embedded&v=nvyoT2jpFTE
" target="_blank"><img src="http://img.youtube.com/vi/nvyoT2jpFTE/0.jpg" 
alt="MAC Guide - Import API Demos Sample" width="240" height="180" border="10" /></a>

The steps from the video can be followed in section 2.1+

### 2.1 Open SDK Manager

The ...

[![Lawn Mower Video](http://img.youtube.com/vi/nvyoT2jpFTE/0.jpg)](http://www.youtube.com/embed/nvyoT2jpFTE?feature=player_embedded)

### 2.2 Select API Demos Sample from Version 2.3

Select the SDK Version 2.3 for its samples

[![Lawn Mower Video](http://img.youtube.com/vi/nvyoT2jpFTE/0.jpg)](http://www.youtube.com/embed/nvyoT2jpFTE?feature=player_embedded)

Select API Demos from the list of 2.3 samples

[![Lawn Mower Video](http://img.youtube.com/vi/nvyoT2jpFTE/0.jpg)](http://www.youtube.com/embed/nvyoT2jpFTE?feature=player_embedded)

## 3 Run sample implementation on Emulator

### 3.1 Defining an Android Virtual Device

The ...

[![Lawn Mower Video](http://img.youtube.com/vi/nvyoT2jpFTE/0.jpg)](http://www.youtube.com/embed/nvyoT2jpFTE?feature=player_embedded)

### 3.2 Starting the Emulator

The ...

[![Lawn Mower Video](http://img.youtube.com/vi/nvyoT2jpFTE/0.jpg)](http://www.youtube.com/embed/nvyoT2jpFTE?feature=player_embedded)

### 3.3 Run API Demos sample on Emulator

The ...

[![Lawn Mower Video](http://img.youtube.com/vi/nvyoT2jpFTE/0.jpg)](http://www.youtube.com/embed/nvyoT2jpFTE?feature=player_embedded)

## 4 Run sample implementation on Actual Device

The ...

[![Lawn Mower Video](http://img.youtube.com/vi/nvyoT2jpFTE/0.jpg)](http://www.youtube.com/embed/nvyoT2jpFTE?feature=player_embedded)

### 4.1 Enabling On-device Developer Options

Android-powered devices have a host of developer options that you can access on the phone, which let you:

* Enable debugging over USB.

* Quickly capture bug reports onto the device.

* Show CPU usage on screen.

* Draw debugging information on screen such as layout bounds, updates on GPU views and hardware layers, and other information.

* Plus many more options to simulate app stresses or enable debugging options.

To access these settings, open the Developer options in the system Settings. On Android 4.2 and higher, the Developer options screen is hidden by default. 

To make it visible:
* 1 Go to Settings 
* 2 Then to "About phone"
* 3 The tap Build number seven times

Return to the previous screen to find Developer options at the bottom.

Note: Check out [Using Hardware Devices](http://developer.android.com/tools/device.html#developer-device-options) for more detail on this configuration process (or for troubleshooting).

### 4.2 Run API Demos sample on Device

The ...

[![Lawn Mower Video](http://img.youtube.com/vi/nvyoT2jpFTE/0.jpg)](http://www.youtube.com/embed/nvyoT2jpFTE?feature=player_embedded)