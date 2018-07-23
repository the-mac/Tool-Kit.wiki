## This MAC Guide describes how to run your first Android application using the Studio IDE.

In this guide, you will be covering the following topics:
* [Download Android Studio Development Environment](https://github.com/the-mac/Tool-Kit/wiki/Android-(Studio)-HowTo#1-download-extract-and-open-a-studio-version)
* [Import Android SDK and Sample Project](https://github.com/the-mac/Tool-Kit/wiki/Android-(Studio)-HowTo#2-import-api-demos-sample-project-and-android-sdk)
* [Run sample implementation on Emulator](https://github.com/the-mac/Tool-Kit/wiki/Android-(Studio)-HowTo#3-run-sample-implementation-on-emulator)
* [Run sample implementation on Actual Device](https://github.com/the-mac/Tool-Kit/wiki/Android-(Studio)-HowTo#4-run-sample-implementation-on-actual-device)

Note: If you have Studio with the Android Plugin already you can skip to section 2, where there is a supplementary video that shows how to use Android Studio in action.

The guide concludes with running the Android sample source code from section 2 on a hardware device.

## 1 Download, Extract and Open a Studio Version

### 1.1 Choose your version of Studio

There is a new version of Studio that can be downloaded [here](https://developer.android.com/studio/). 

[![Download Studio](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-22%20at%203.21.14%20AM.png)](https://developer.android.com/studio/)

There are also many other platforms available from the Android organization listed below (CTRL + Click to open all downloads in a new window or tab).

[![Download Studio](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-16%20at%203.08.58%20AM.png)](https://developer.android.com/studio/#downloads)


### 1.2 Extract the zip/dmg file

After downloading the file, extract it with your archive opener (e.g., [7Zip](http://www.7-zip.org/), [WinRar](http://www.win-rar.com/download.html), etc.).

### 1.3 Execute the Studio Application

Once you can execute the Studio file, it will present a few options for you to select.

![Execute Studio](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-16%20at%203.59.52%20AM.png)


## 2 Import API Demos Sample project and Android SDK

### 2.0 Open SDK Manager

Click the "Configure" option on the bottom of the Studio dialog, then click "SDK Manager".

![Open SDK Manager](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-23%20at%202.09.58%20AM.png)


### 2.1 Download Android Version 2.3.3 SDK

The SDK Manager will open and you can then select "Android 2.3.3 (Gingerbread)", and then click "Apply".

![Select SDK](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-23%20at%201.53.51%20AM.png)

Note: If you do not have "Android 2.3.3 (API 10)" SDK, then you can not use the imported project (below).

### 2.2 Open Android Source Code Page

There is a legacy version of the API Demos that can be downloaded [here](https://android.googlesource.com/platform/development/+/gingerbread-release/samples/ApiDemos). 

[![Download API Demos](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-23%20at%202.19.47%20AM.png)](https://android.googlesource.com/platform/development/+/gingerbread-release/samples/ApiDemos)

When saving the archive file, you can shorten the name similar to the screen shot below:

![Save API Demos](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-23%20at%202.25.11%20AM.png)

After downloading the tar.gz file, extract it with your archive opener (e.g., [7Zip](http://www.7-zip.org/), [WinRar](http://www.win-rar.com/download.html), etc.).


### 2.3 Import API Demos Sample

Select "Import Project" option on the Studio dialog

![Execute Studio](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-16%20at%203.59.52%20AM.png)

Select the project from the directory where you saved it:

![Import Project (Gradle, Eclipse ADT, etc.)](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-23%20at%202.27.05%20AM.png)

Name the project, click "Next", then "Finish"

![Name the project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-23%20at%202.27.44%20AM.png)

### 2.4 Fix Bug in build.gradle file

Finally, the app/build.gradle file needs an update to get rid of the following error:

![Bug From Android SDK](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-23%20at%202.32.24%20AM.png)

The old version of a portion of the android section in build.gradle: 
```bash
compileSdkVersion 26
buildToolsVersion "26.0.2"

defaultConfig {
        applicationId "com.example.android.apis"

        testApplicationId "com.example.android.apis.tests"
        testInstrumentationRunner "android.test.InstrumentationTestRunner"
}
```

The new version of a portion of the android section in build.gradle:
```bash
compileSdkVersion 10

defaultConfig {
        applicationId "com.example.android.apis"

        // Defines the minimum API level required to run the app.
        minSdkVersion 10

        // Specifies the API level used to test the app.
        targetSdkVersion 10.

        testApplicationId "com.example.android.apis.tests"
        testInstrumentationRunner "android.test.InstrumentationTestRunner"
}
```

### 2.5 Fix Bug in progressbar_2.xml file

There a few small bugs in the Android XML file progressbar_2.xml that need to be fixed.

![Bug From Android SDK](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-27%20at%209.24.20%20PM.png)

To fix this bug you can simply replace all instances of "+android:" with "+" within progressbar_2.xml.

![Bug Fix For progressbar_2](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-27%20at%209.24.36%20PM.png)



## 3 Run sample implementation on Emulator


### 3.0 Run API Demos Sample on Emulator

The image below links to a video that provides an example of how to run an Android SDK sample. (CTRL + Click to open video in a new window or tab).

[![Run API Demos](http://share.gifyoutube.com/v9Dgaa.gif)](http://www.youtube.com/embed/7YkEVkkWJ_w?feature=player_embedded)

The steps from the video can be followed in section 3.1+



### 3.1 Create the Emulator

Click the icon on the Menu bar that resembles a phone (with an Android in front of it).

![Create the Emulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-16%20at%201.18.56%20PM.png)

The AVD Manager will open and you can then select "Create" on the top right of dialog.

![Create](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.46.18%20PM.png)

Note: If you do not have "Android 2.4.3 (API 10)" or higher, "SDK Platform" you will need it for the emulator to run the sample.



You will now see the "Create new Android Virtual Device (AVD)".

![Create new Android Virtual Device](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.44.52%20PM.png)


You will then fill in details for the AVD, please take note of the defaults used in example.

![Android Virtual Device Details](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.47.04%20PM.png)

Once the details are fill into the device, you can then start the emulator.

### 3.2 Starting the Emulator

After selecting the emulator that you created, click the Start button on the right hand side of the AVD Manager.

![Starting the Emulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.47.26%20PM.png)

There will be another dialog titled "Launch Options" that will show, but you can simply press "Launch" to start the emulator.

![Launch the Emulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.47.52%20PM.png)

The Emulator will launch and load (for the next minute roughly).

![Loading Emulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.48.22%20PM.png)



### 3.3 Run API Demos sample on Emulator

The emulator is now ready for the API Demos App, so we can go to the "Run" Menu (or right click in Package Explorer) to run the application.

![Run API Demos](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.49.13%20PM.png)

Now Right Click project for "Context Menu" -> "Run As" -> "Android Application"

The API Demos Application running on the emulator will look as follows:

![Running on Emulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.50.01%20PM.png)



## 4 Run sample implementation on Actual Device


### 4.1 Enabling On-device Developer Options

To access Developer settings, open the Developer options in the system Settings. On Android 5.2 and higher, the Developer options screen is hidden by default.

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

Note: Check out [Using Hardware Devices](http://developer.android.com/tools/device.html#developer-device-options) for more detail on this configuration process (or for troubleshooting).


### 4.2 Run API Demos sample on Device

The device is now ready for the API Demos App, so we can go to the "Run" Menu (or right click in Package Explorer) to run the application.

![Run API Demos](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.49.13%20PM.png)

Now Right Click project for "Context Menu" -> "Run As" -> "Android Application"

The API Demos Application running on the device will look as follows:

![Running on Emulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screenshot_2015-05-28-23-22-03.png)
