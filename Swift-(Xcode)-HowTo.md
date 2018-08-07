### This MAC Guide describes how to create your first Objective-C application using an Xcode 6.1.1+ IDE.

In this MAC Guide, you will be covering the following topics:
* [Download, Install and Open Xcode 6.1.1+ (on an Apple Operating System)](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)-HowTo#1-download-install-and-open-an-xcode-611-version)
* [Create project, paste source code into main.swift and run source](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)-HowTo#2-create-project-paste-source-code-into-mainm-and-run-source)
* [Edit pasted source in main.swift and run (as Swift Developer)](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)-HowTo#3-edit-pasted-source-in-mainm-and-run-as-an-objective-c-developer)

Xcode 6.1.1+ IDEs were chosen based upon current support of iOS devices (running iOS 8.0) in graphic below (click graphic to see [List of iOS Devices](http://en.wikipedia.org/wiki/List_of_iOS_devices)):

[![Current iOS devices running iOS 8.0](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%2011.24.17%20PM.png)](http://en.wikipedia.org/wiki/List_of_iOS_devices)

If you have an Xcode that is 6.1.1+ already, you can skip to section 2 where it shows how to use an Xcode 6.1.1+ IDE in action. The guide concludes with editing the Objective-C source code from section 2 and running with a new implementation.

## 1 Download, Install and Open an Xcode 6.1.1+ Version
By default, Xcode development is done on an Apple device. This guide was completed using OSX 10.9.4 with Xcode 6.1.1. As a side note, there are [alternative](https://blog.udemy.com/xcode-on-windows/) means to building source code for apple devices.

### 1.1 Choose your version of Xcode

All versions of Xcode can be downloaded [here](https://developer.apple.com/downloads/). There are many other versions of Xcode available from Apple listed behind the site linked below (CMD + Click to open all downloads in a new window or tab).

[![Download Xcode](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%2011.23.53%20PM.png)](https://developer.apple.com/downloads/)

* If you are using Mavericks, you can use [Xcode 6.1.1](http://adcdownload.apple.com/Developer_Tools/xcode_6.1.1/xcode_6.1.1.dmg).

* If you are using Yosemite, you can use the lastest (as of 06/04/15) [Xcode 6.3.2](http://adcdownload.apple.com/Developer_Tools/Xcode_6.3.2/Xcode_6.3.2.dmg).

If developing for the iPhone 6 and iPhone 6 plus, you will need at least version 8.0 of iOS (see iOS devices graphic above), regardless of what OS the source is written on.

### 1.2 Install the dmg file

After downloading the dmg file, Install it by double clicking it.

![Install dmg containing Xcode](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-05%20at%2012.55.14%20AM.png)

Then drag the Xcode.app file into the Applications folder.

![Drag dmg to Applications](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-05%20at%2012.56.16%20AM.png)

### 1.3 Execute the Xcode.app (6.1.1+) Application

Once you can execute the Xcode 6.1.1+ file, it will prompt you to create/select a project.

![Create a project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/XCodeProjectCreation.png)

## 2 Create project, paste source code into main.m and run source

### 2.1 Create an Xcode 6.1.1+ project

In this case we're going to choose the OSX Application, "Command Line Tool" project template.

![Create Xcode 6.1.1+ project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-05%20at%2012.03.37%20AM.png)

### 2.2 Copy source code

Highlight the source code below and copy it (CMD + C or Right Click)

	#import <Foundation/Foundation.h>
	
	int main(int argc, const char * argv[]) {
	    @autoreleasepool {
	        
	        NSLog(@"This program creates a yard to a specific size...\n");
	        
	        // create (length, width & area) variables for the yard and house
	        double yardLength = 0.0, yardWidth = 0.0, yardArea = 0.0;
	        
	        // yardArea and houseArea calculations will be made here
	        yardArea = (yardWidth * yardLength);
	        
	        // formatting for theses values will be output here
	        NSLog(@"The area of the yard is %f\n", yardArea);
	    }
	    return 0;
	}

See more on the main method in the [Mac Developer Library](https://developer.apple.com/library/mac/documentation/General/Conceptual/MOSXAppProgrammingGuide/CoreAppDesign/CoreAppDesign.html) and the [iOS Developer Library](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/TheAppLifeCycle/TheAppLifeCycle.html).


### 2.3 Paste the source code

Highlighting the source code inside of main.m

![Highlight Default Source](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-05%20at%2012.22.47%20AM.png)

Paste over the default source code with the copied content from above.

![Paste Source](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-05%20at%2012.22.54%20AM.png)


### 2.4 Run the source code

Go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-05%20at%201.26.35%20AM.png)

You should get the following result:

       This program creates a yard to a specific size...
       The area of the yard is 0.0

## 3 Edit pasted source in main.m and run (As an Objective-C Developer)

### 3.1 Edit the Source Code

Add the following changes to the pasted source code and you will get an output showing a new Yard Area.

       double yardLength = 10.0, yardWidth = 10.0, yardArea = 0.0;
			
### 3.2 Run the edited source code

Go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-05%20at%201.26.35%20AM.png)

You should get the following result:

       This program creates a yard to a specific size...
       The area of the yard is 100.0
       