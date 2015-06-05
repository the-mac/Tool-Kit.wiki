## This tutorial describes how to run your first iOS application using the Xcode IDE.

Prerequisites for this guide are HowTo:
* [Build an Objective-C Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)---How-To)

In this guide, you will be covering the following topics:
* [Download/Import sample project from iOS Developer Library](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)--HowTo#2-import-api-demos-sample-project-from-iOS-sdk)
* [Run sample implementation on Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)--HowTo#3-run-sample-implementation-on-Simulator)
* [Run sample implementation on Actual Device](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)--HowTo#4-run-sample-implementation-on-actual-device)

Note: If you have Xcode with the iOS 8.0 SDK already you can skip to section 2, where there is a supplementary video that shows how to use iOS Xcode in action. 

The guide concludes with running the iOS sample source code from section 2 on a hardware device.



## 1 Set Up Xcode Environment for iOS 8.0+

### 1.1 Follow HowTo [Build an Objective-C Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)---How-To)
Note: With this guide you can learn the basics of how to work with Xcode projects and some of its nifty features. 

The most relevant section is [#1 Download, Extract and Open an Xcode Version](#), and the remaining sections help to familiarize with Xcode.



## 2 Import UICatalog Sample project from iOS Developer Library

### 2.0 Download UICatalog Sample from iOS Developer Library

The image below links to a video that provides an example of how to import an iOS Developer Library sample. 
(CTRL + Click to open video in a new window or tab).

[![Download/Import UICatalog Sample](http://share.gifyoutube.com/Ke0qrp.gif)](http://www.youtube.com/embed/YeG9A0RBy2I?feature=player_embedded)

The steps from the video can be followed in section 2.1+



### 2.1 Open iOS Developer Library

Search for UIKit Controls and then click the result in Google (titled "UICatalog: Creating and Customizing UIKit Controls").

![Search for UIKit](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.09.03%20PM.png)

Then click "Download Sample Code" on the top left of Developer Library page, to download the needed content.

![Download Sample Code](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.11.56%20PM.png)



### 2.2 Open Objective-C UICatalog Sample

Extract New iOS Sample Project under a folder of your choosing, and in the extracted folder "UICatalogCreatingandCustomizingUIKitControlsObj-CandSwift" Select the Objective-C sample

![New iOS Sample Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.13.37%20PM.png)

Double Click on UICatalog.xcodeproj

![Double Click](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.13.58%20PM.png)



### 2.4 Fix Bug in iOS SDK Sample

Finally, there is a small bug in the iOS XML file progressbar_2.xml that needs to be fixed.

![Bug From iOS SDK](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-27%20at%209.24.20%20PM.png)

To fix this bug you can simply replace all instances of "+iOS:" with "+" within progressbar_2.xml.

![Bug Fix For UICatalog](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-27%20at%209.24.36%20PM.png)



## 3 Run sample implementation on Simulator



### 3.0 Run UICatalog Sample from iOS 2.3 SDK on Simulator

The image below links to a video that provides an example of how to run an iOS SDK sample. (CTRL + Click to open video in a new window or tab).

[![Run UICatalog](http://share.gifyoutube.com/v9Dgaa.gif)](http://www.youtube.com/embed/7YkEVkkWJ_w?feature=player_embedded)

The steps from the video can be followed in section 3.1+


### 3.1 Starting Simulator and Running UICatalog

The Simulators are ready to be started for the UICatalog App, but you need to select which one you would like to use:

![Run UICatalog](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.15.47%20PM.png)

Go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.16.14%20PM.png)

The UICatalog Application running on the Simulator will currently look as follows:

![Running on Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.17.33%20PM.png)


### 3.2 Resizing/Scaling the Simulator

The Simulator may be a bit larger than expected, so you can resize it as follows:

![Scaling Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.28.17%20PM.png)

The new Simulator size may be suitable to your needs, but you can always go back and change it again:

![Scaling Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.17.48%20PM.png)

The API Demos Application running on the Simulator will finally look as follows:

![Running on Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.18.23%20PM.png)


## 4 Run sample implementation on Actual Device


### 4.1 Enabling On-device Developer Options

To access Developer settings, open the Developer options in the system Settings. On iOS 4.2 and higher, the Developer options screen is hidden by default. 

To enable it, you can go to System Settings (where you can set date and time settings).

* Scroll to the bottom and click on "About phone".

![About Phone](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/about-phone.jpg)

About Phone

* In the list displayed, find the heading called "Build number". It is usually at the bottom of the list.

![Build Number](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/build-number.jpg)

Build Number

* Tap on the "Build number" seven times (sounds funny, I know).

![Developer options](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/developer-options.jpg)

Developer options is now turned on. You will find it in the Settings (the previous menu) usually right above "About phone".

After returning to the previous screen to find Developer options at the bottom, enter "Developer Options" and Enable debugging over USB.

Note: Check out [Using Hardware Devices](http://developer.iOS.com/tools/device.html#developer-device-options) for more detail on this configuration process (or for troubleshooting).


### 4.2 Run UICatalog sample on Device

The device is now ready for the UICatalog App, so we can go to the "Run" Menu (or right click in Package Explorer) to run the application.

![Run UICatalog](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.49.13%20PM.png)

Now Right Click project for "Context Menu" -> "Run As" -> "iOS Application"

The UICatalog Application running on the device will look as follows:

![Running on Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screenshot_2015-05-28-23-22-03.png)
