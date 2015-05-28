## This tutorial describes how to create your first Android application using the Eclipse IDE.

Prerequisites for this guide are HowTo:
* [Build a Java Application (in Eclipse)](https://github.com/the-mac/Tool-Kit/wiki/Java-(Eclipse)---How-To)

In this guide, you will be covering the following topics:
* [Set Up Eclipse Environment for Android](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)---HowTo#1-set-up-eclipse-environment-for-android)
* [Import sample project from Android SDK](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)---HowTo#2-import-sample-project-from-android-sdk)
* [Run sample implementation on Emulator](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)---HowTo#1-set-up-eclipse-environment-for-android)
* [Run sample implementation on Actual Device](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)---HowTo#1-set-up-eclipse-environment-for-android)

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

    https://dl-ssl.google.com/android/eclipse/

Note: The Android Developer Tools update site requires a secure connection. Make sure the update site URL you enter starts with HTTPS.
Click OK.

* In the Available Software dialog, select the checkbox next to Developer Tools and click Next.

* In the next window, you'll see a list of the tools to be downloaded. Click Next.

* Read and accept the license agreements, then click Finish.

If you get a security warning saying that the authenticity or validity of the software can't be established, click OK.

* When the installation completes, restart Eclipse.

Note: Check out [Installing the Eclipse Plugin](http://developer.android.com/sdk/installing/installing-adt.html) for more detail on this configuration process (or for troubleshooting).


## 2 Import sample project from Android SDK

### 2.0 Download Sample from Android 2.2 SDK

The image below is a video that provides an example of how to import sample project. 
(CTRL + Click to open video in a new window or tab).

[![Lawn Mower Video](http://img.youtube.com/vi/nvyoT2jpFTE/0.jpg)](http://www.youtube.com/embed/nvyoT2jpFTE?feature=player_embedded)

The steps from the video can be followed in section 2.1+

### 2.1 Open SDK Manager

The image below is a video that provides an example of how to generate a Java project. 
(CTRL + Click to open video in a new window or tab).

[![Lawn Mower Video](http://img.youtube.com/vi/nvyoT2jpFTE/0.jpg)](http://www.youtube.com/embed/nvyoT2jpFTE?feature=player_embedded)

The source code from the video can be copied from section 2.2

### 2.2 Select SDK Sample from Version 2.2

Highlight the source code below and copy it (CTRL + C or Right Click)

       public class LawnMower {

           /**
            * The main method is the entry point to Java programs.
            * @param args The arguments sent in from the command line
            */
           public static void main(String[] args) {
               System.out.println("This program creates a yard to a specific size...");
    
               // create (length, width & area) variables for the yard and house 
               double yardLength = 0.0, yardWidth = 0.0, yardArea = 0.0;
        
               // yardArea and houseArea calculations will be made here
               yardArea = (yardWidth * yardLength);
        
               // formatting for theses values will be output here
               System.out.println("\nThe area of the yard is " + yardArea);
           }
       }
See more on the main method at [Oracle's Getting Started Guide](http://docs.oracle.com/javase/tutorial/getStarted/application/index.html).
### 2.3 Paste the source code

Paste the source code by right clicking in the Package Explorer and pasting the copied content.

![Paste Source](http://cse.spsu.edu/cslab/tutors/Tutorials/Java/template_imgs/shot_0_1.png)

### 2.4 First project created

Your project is now generated for you in the package explorer, with the following project structure.

![First Project](http://cse.spsu.edu/cslab/tutors/Tutorials/Java/template_imgs/shot_0_1_1.png)

### 2.5 Run the project

Now that you have a project, you can now run your application. To start the Java Application, select your project by right click on it, Then select Run-As-> Java Application . You should get the following result:

       This program creates a yard to a specific size...
       The area of the yard is 0.0

## 3 Run sample implementation on Emulator

### 3.1 ...



## 4 Run sample implementation on Actual Device

### 4.1 Enabling On-device Developer Options

Android-powered devices have a host of developer options that you can access on the phone, which let you:

* Enable debugging over USB.

* Quickly capture bug reports onto the device.

* Show CPU usage on screen.

* Draw debugging information on screen such as layout bounds, updates on GPU views and hardware layers, and other information.

* Plus many more options to simulate app stresses or enable debugging options.

* To access these settings, open the Developer options in the system Settings. On Android 4.2 and higher, the Developer options screen is hidden by default. To make it visible, go to Settings > About phone and tap Build number seven times. Return to the previous screen to find Developer options at the bottom.

### 4.2 Rename the Project

Enter the new name that you want your project to have.

![Rename Project](http://cse.spsu.edu/cslab/tutors/Tutorials/Java/template_imgs/shot_0_1_3.png)

## 5 Deleting a project

### 5.1 Select project to be deleted

Right Click on the project's name, then select Delete.

![Select Project](http://cse.spsu.edu/cslab/Tutors/Tutorials/Java/template_imgs/shot_2_1.png)

### 5.2 Delete the project

There will be a prompt for deleting the project where you can delete it from the computer completely.

![Delete Project](http://cse.spsu.edu/cslab/tutors/Tutorials/Java/template_imgs/shot_2_2.png)


## 6 Import an existing project

### 6.1 Choose import option

Right Click in the Package Explorer, then select Import.

![Select Package Explorer](http://cse.spsu.edu/cslab/tutors/Tutorials/Java/template_imgs/shot_2_3.png)

### 6.2 Select import type

Choose the option to import an Existing Project into Workspace.

![Import Option](http://cse.spsu.edu/cslab/tutors/Tutorials/Java/template_imgs/shot_2_4.png)

### 6.3 Choose the folder

Select the Browse button, then select the project folder that you want to import (e.g., LawnCare).

![Choose Folder](http://cse.spsu.edu/cslab/tutors/Tutorials/Java/template_imgs/shot_2_5.png)

### 6.4 Complete import with correct file path

You will then have the directory selected where your project is, now click Finish to bring in your project under its previous project settings.

![Complete Import](http://cse.spsu.edu/cslab/tutors/Tutorials/Java/template_imgs/shot_2_6.png)

## 7 Running the Application (As a Java Programmer)

### 7.1 Edit the Source Code

Adding the following changes to the existing source code and you will get an output showing a Yard Area.

       double yardLength = 10.0, yardWidth = 10.0, yardArea = 0.0;
			
### 7.2 Run the Project

To start the Java Application, select your project by right click on it, Then select Run-As-> Java Application . You should get the following result:

       This program creates a yard to a specific size...
       The area of the yard is 100.0