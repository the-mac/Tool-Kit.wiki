## This MAC Guide describes how to run your first iOS application using the Xcode IDE.

Prerequisites for this guide are HowTo:
* [Build an Swift Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Swift-(Xcode)-HowTo)
OR 
* [Build an Objective-C Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)-HowTo)

In this guide, you will be covering the following topics:
* [Set Up Xcode Environment for iOS 8.0+](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#1-set-up-xcode-environment-for-ios-80)
* [Download/Run UICatalog Sample (Simulator)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#2-downloadrun-uicatalog-sample-simulator)
* [Run sample implementation on Actual Device](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#3-run-sample-implementation-on-actual-device)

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

### 3.1 Follow Apple's [Maintaining Your Signing Identities and Certificates](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/MaintainingCertificates/MaintainingCertificates.html) Guide
Note: With this guide you can learn the basics of how to code sign your app, letting users trust that your app has been created by a source known to Apple and that it hasn’t been tampered with.

**KEEP IN MIND** This step requires a [License To Publish](https://developer.apple.com/programs/ios/) with Apple through [iTunes Connect](https://itunesconnect.apple.com/WebObjects/iTunesConnect.woa). But, you can always share a License with another iOS Developer, because with this License you can register up to 100 devices per year that your team can use for development and testing.

The most relevant sections are [Viewing Signing Identities and Provisioning Profiles](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/MaintainingCertificates/MaintainingCertificates.html#//apple_ref/doc/uid/TP40012582-CH31-SW4) and [Requesting Signing Identities](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/MaintainingCertificates/MaintainingCertificates.html#//apple_ref/doc/uid/TP40012582-CH31-SW6), and the remaining sections help to familiarize with App Distribution Guidelines.

###3.2 Find the UDID of iPhone, iPad or iPod Touch

Connect your device with the USB cable, then start iTunes on your Windows or Mac.

![About Phone](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%202.22.35%20PM.png)

Now select your iPhone, iPad or iPod under the Devices icon which is on the top.

![About Phone](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%202.26.32%20PM.png)

Click your Device Name like “Christopher's iPhone” and ensure the Summary Option is selected.

![About Phone](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%202.29.04%20PM.png)

In the Content Pane (to the right) you will find Serial Number. Click on “Serial Number”.

![About Phone](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%202.30.08%20PM.png)

Note: After clicking ‘Serial Number’ it changes to “UDID” and displays the number you will need to copy.

Next you will copy (Ctrl + C on Windows and Command + C on Mac) the 40-digit UDID.

### 3.3 Add Device Online - For Beta Testing

Open the Developer options on [developer.apple.com](https://developer.apple.com/account/ios/device/deviceCreate.action?formID=41428256), to access iOS Developer Devices.

![Developer Devices](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%206.21.12%20PM.png)

Then add a device UDID to the list:

![Build Number](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%206.24.08%20PM.png)

### 3.4 Add Device To Profile - For Beta Testing

Open the Developer options on [developer.apple.com](https://developer.apple.com/account/ios/profile/profileList.action), to access iOS Developer Profiles.

![Developer Profiles](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%206.29.05%20PM.png)

There will be a few steps involving the selection of the App ID that you chose in Xcode Settings and the generated certificate (in [Step 3.1](https://github.com/the-mac/Tool-Kit/wiki/iOS-%28Xcode%29-HowTo#31-follow-apples-maintaining-your-signing-identities-and-certificates-guide)), but once completed we get to select the device(s) to add to the profile:

![Add Device(s)](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%206.37.47%20PM.png)

Your device is now development ready, and you can run the project.

Note: Check out [Launching Your App on Devices](https://developer.apple.com/library/mac/documentation/IDEs/Conceptual/AppDistributionGuide/LaunchingYourApponDevices/LaunchingYourApponDevices.html) for more detail on this configuration process (or for troubleshooting).


### 3.5 Run UICatalog sample on Device

The device is now ready to be started for the UICatalog App, but you need to select it from the device list:

![Run UICatalog](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.15.47%20PM.png)

The device is now ready for the UICatalog App, so you can go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.16.14%20PM.png)

The UICatalog Application running on the device will look as follows:

![Running on Device](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/IMG_0001.PNG)
