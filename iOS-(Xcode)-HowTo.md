## This tutorial describes how to run your first iOS application using the Xcode IDE.

Prerequisites for this guide are HowTo:
* [Build an Objective-C Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)---How-To)

In this guide, you will be covering the following topics:
* [Set Up Xcode Environment for iOS](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)--HowTo#1-set-up-Xcode-environment-for-iOS)
* [Download/Import sample project from iOS Developer Library](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)--HowTo#2-import-api-demos-sample-project-from-iOS-sdk)
* [Run sample implementation on Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)--HowTo#3-run-sample-implementation-on-Simulator)
* [Run sample implementation on Actual Device](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)--HowTo#4-run-sample-implementation-on-actual-device)

Note: If you have Xcode with the iOS 6.1 SDK already you can skip to section 2, where there is a supplementary video that shows how to use iOS Xcode in action. 

The guide concludes with running the iOS sample source code from section 2 on a hardware device.



## 1 Set Up Xcode Environment for iOS



### 1.1 Follow HowTo [Build a Objective-C Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)---How-To)
Note: With this guide you can learn the basics of how to work with Xcode projects and some of its nifty features. 

The most relevant section is [#1 Download, Extract and Open an Xcode Version](https://github.com/cdm2012/Hello-World/wiki/Hello-Objective-C#1-download-extract-and-open-an-Xcode-version), and the remaining sections help to familiarize with Xcode.



### 1.2 Add iOS SDK

To add the ADT SDK to Xcode:

* Start Xcode, then select Help > Install New Software.

* Click Add, in the top-right corner.

* In the Add Repository dialog that appears, enter "ADT SDK" for the Name and the following URL for the 

URL:

`https://dl-ssl.google.com/iOS/Xcode/`

Note: The iOS Developer Tools update site requires a secure connection. Make sure the update site URL you enter starts with HTTPS.
Click OK.

* In the Available Software dialog, select the checkbox next to Developer Tools and click Next.

* In the next window, you'll see a list of the tools to be downloaded. Click Next.

* Read and accept the license agreements, then click Finish.

If you get a security warning saying that the authenticity or validity of the software can't be established, click OK.

* When the installation completes, restart Xcode.

Note: Check out [Installing the Xcode SDK](http://developer.iOS.com/sdk/installing/installing-adt.html) for more detail on this configuration process (or for troubleshooting).



## 2 Import API Demos Sample project from iOS SDK



### 2.0 Download API Demos Sample from iOS 2.3 SDK

The image below links to a video that provides an example of how to import an iOS SDK sample. 
(CTRL + Click to open video in a new window or tab).

[![Download/Import API Demos Sample](http://share.gifyoutube.com/Ke0qrp.gif)](http://www.youtube.com/embed/YeG9A0RBy2I?feature=player_embedded)

The steps from the video can be followed in section 2.1+



### 2.1 Open SDK Manager

Click the icon on the Menu bar that resembles a Box (with an iOS in it).

![Open SDK Manager](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.53.25%20AM.png)

Then click "Deselect All" on the bottom center of SDK Manager, to only download the needed content.

![Deselect All](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%205.18.40%20AM.png)



### 2.2 Download Samples from iOS Version 2.3

The SDK Manager will open and you can then select "Samples For SDK" under "iOS 2.3.3 (API 10)".

Note: If you do not have "iOS 2.3.3 (API 10)", "SDK Platform" you will need it as well for the sample to work.

![Select Samples](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%205.09.20%20AM.png)

Click "Install 1 Package" on the bottom right of SDK Manager, or "Install 2 Packages" if adding "SDK Platform".

![Install 1 Package](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%205.16.07%20AM.png)



### 2.3 Select API Demos Sample from Version 2.3

Create New iOS Sample Project, under the other category

![New iOS Sample Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.30.42%20PM.png)

In the Wizard options select "iOS Sample Project"

![Wizard options](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/SelectiOSSampleProject.png)

Select the SDK Version 2.3 for its samples

![Select the SDK Version](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/SelectBuildTarget.png)

Select API Demos from the list of 2.3 samples

![Select API Demos](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/SelectSample.png)



### 2.4 Fix Bug in iOS SDK Sample

Finally, there is a small bug in the iOS XML file progressbar_2.xml that needs to be fixed.

![Bug From iOS SDK](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-27%20at%209.24.20%20PM.png)

To fix this bug you can simply replace all instances of "+iOS:" with "+" within progressbar_2.xml.

![Bug Fix For API Demos](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-27%20at%209.24.36%20PM.png)



## 3 Run sample implementation on Simulator



### 3.0 Run API Demos Sample from iOS 2.3 SDK on Simulator

The image below links to a video that provides an example of how to run an iOS SDK sample. (CTRL + Click to open video in a new window or tab).

[![Run API Demos](http://share.gifyoutube.com/v9Dgaa.gif)](http://www.youtube.com/embed/7YkEVkkWJ_w?feature=player_embedded)

The steps from the video can be followed in section 3.1+



### 3.1 Create the Simulator

Click the icon on the Menu bar that resembles a phone (with an iOS inside of it).

![Create the Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.45.51%20PM.png)

The AVD Manager will open and you can then select "Create" on the top right of dialog.

![Create](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.46.18%20PM.png)

Note: If you do not have "iOS 2.3.3 (API 10)" or higher, "SDK Platform" you will need it for the Simulator to run the sample.



You will now see the "Create new iOS Virtual Device (AVD)".

![Create new iOS Virtual Device](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.44.52%20PM.png)


You will then fill in details for the AVD, please take note of the defaults used in example.

![iOS Virtual Device Details](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.47.04%20PM.png)

Once the details are fill into the device, you can then start the Simulator.

### 3.2 Starting the Simulator

After selecting the Simulator that you created, click the Start button on the right hand side of the AVD Manager.  

![Starting the Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.47.26%20PM.png)

There will be another dialog titled "Launch Options" that will show, but you can simply press "Launch" to start the Simulator.

![Launch the Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.47.52%20PM.png)

The Simulator will launch and load (for the next minute roughly).

![Loading Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.48.22%20PM.png)

 

### 3.3 Run API Demos sample on Simulator

The Simulator is now ready for the API Demos App, so we can go to the "Run" Menu (or right click in Package Explorer) to run the application.

![Run API Demos](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.49.13%20PM.png)

Now Right Click project for "Context Menu" -> "Run As" -> "iOS Application"

The API Demos Application running on the Simulator will look as follows:

![Running on Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.50.01%20PM.png)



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


### 4.2 Run API Demos sample on Device

The device is now ready for the API Demos App, so we can go to the "Run" Menu (or right click in Package Explorer) to run the application.

![Run API Demos](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.49.13%20PM.png)

Now Right Click project for "Context Menu" -> "Run As" -> "iOS Application"

The API Demos Application running on the device will look as follows:

![Running on Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screenshot_2015-05-28-23-22-03.png)
