## This MAC Guide describes how to run your first iOS application using the Xcode IDE.

Prerequisites for this guide are HowTo:
* [Build an Objective-C Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)-HowTo)

In this guide, you will be covering the following topics:
* [Set Up Xcode Environment for iOS 8.0+](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#1-set-up-xcode-environment-for-ios-80)
* [Download/Run UICatalog Sample (Simulator)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#2-downloadrun-uicatalog-sample-simulator)
* [Run sample implementation on Actual Device](#)

Note: If you have Xcode with the iOS 8.0 SDK already you can skip to section 2, where there is a supplementary video that shows how to use iOS Xcode in action. 

The guide concludes with running the iOS sample source code from section 2 on a hardware device.



## 1 Set Up Xcode Environment for iOS 8.0+

### 1.1 Follow HowTo [Build an Objective-C Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)-HowTo)
Note: With this guide you can learn the basics of how to work with Xcode projects and some of its nifty features. 

The most relevant section is [#1 Download, Install and Open an Xcode 6.1.1+ Version](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)-HowTo#1-download-install-and-open-an-xcode-611-version), and the remaining sections help to familiarize with Xcode.



## 2 Download/Run UICatalog Sample (Simulator)

### 2.0 Download/Run UICatalog Sample (Video)

The image below links to a video that provides an example of how to import an iOS Developer Library sample. 
(CTRL + Click to open video in a new window or tab).

[![Download/Run UICatalog Sample](http://share.gifyoutube.com/mld2NN.gif)](http://www.youtube.com/embed/d-_MVnsDaDA?feature=player_embedded)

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


### 2.3 Starting Simulator and Running UICatalog

The Simulators are ready to be started for the UICatalog App, but you need to select which one you would like to use:

![Run UICatalog](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.15.47%20PM.png)

Go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.16.14%20PM.png)

The UICatalog Application running on the Simulator will currently look as follows:

![Running on Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.17.33%20PM.png)


### 2.4 Resizing/Scaling the Simulator

The Simulator may be a bit larger than expected, so you can resize it to 50% (as seen in the image below):

![Scaling Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.28.17%20PM.png)

The new Simulator size may be suitable to your needs, but you can always go back and change it again:

![Scaling Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.17.48%20PM.png)

The UICatalog Application running on the Simulator will finally look as follows:

![Running on Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.18.23%20PM.png)

## 3 Run sample implementation on Actual Device

###3.1 Find the UDID of iPhone, iPad or iPod Touch

Connect your device with the USB cable.

![About Phone](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/about-phone.jpg)

Start iTunes on your Windows or Mac.

![About Phone](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/about-phone.jpg)

Now select your iPhone or iPod under the Devices menu which is on the left side.

![About Phone](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/about-phone.jpg)

Click your Device Name like “Samrat iPod” and open the Summary Tab.

![About Phone](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/about-phone.jpg)

In the Summary Tab you will find Serial Number. Click on “Serial Number”.

![About Phone](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/about-phone.jpg)

After clicking ‘Serial Number’ it changes to “Identifier (UDID)” and displays the UDID.

![About Phone](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/about-phone.jpg)

Then copy (Ctrl + C on Windows and Command + C on Mac) the 40-digit UDID.

![About Phone](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/about-phone.jpg)

Finally, paste into an email to: The iOS developer that contacted you!

![About Phone](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/about-phone.jpg)

### 3.2 Add Device Online

Open the Developer options on [developer.apple.com](https://developer.apple.com/account/ios/device/deviceCreate.action?formID=41428256), to access iOS Developer Devices.

![About Phone](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/about-phone.jpg)

Then add a device UDID to the list:

![Build Number](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/build-number.jpg)

### 3.3 Add Device To Profile

Open the Developer options on [developer.apple.com](https://developer.apple.com/account/ios/profile/profileList.action), to access iOS Developer Profiles.

![About Phone](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/about-phone.jpg)

Then add a device UDID to the profile:

![Build Number](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/build-number.jpg)

Build Number

* Tap on the "Build number" seven times (sounds funny, I know).

![Developer options](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/developer-options.jpg)

Developer options is now turned on. You will find it in the Settings (the previous menu) usually right above "About phone".

After returning to the previous screen to find Developer options at the bottom, enter "Developer Options" and Enable debugging over USB.

Note: Check out [Using Hardware Devices](http://developer.iOS.com/tools/device.html#developer-device-options) for more detail on this configuration process (or for troubleshooting).


### 3.2 Run UICatalog sample on Device

The device is now ready for the UICatalog App, so we can go to the "Run" Menu (or right click in Package Explorer) to run the application.

![Run UICatalog](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.49.13%20PM.png)

Now Right Click project for "Context Menu" -> "Run As" -> "iOS Application"

The UICatalog Application running on the device will look as follows:

![Running on Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screenshot_2015-05-28-23-22-03.png)
-->
