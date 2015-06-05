### This MAC Guide describes how to create your first Objective-C application using a Xcode 6.1.1+ IDE.

In this MAC Guide, you will be covering the following topics:
* Download, Install and Open Xcode 6.1.1+ (on an Apple Operating System)
* Create a project and designate a name for it
* Paste Source Code into main.m and Run
* Edit Source Code, then run new implementation

Xcode 6.1.1+ IDEs were chosen based upon the support of current iOS devices running iOS 8.0 seen in screen shot below:

![Current iOS devices running iOS 8.0](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%2011.24.17%20PM.png)


If you have an Xcode that is 6.1.1+ already you can skip to section 2, where there is a supplementary video that shows how to use an Xcode that is 6.1.1+ in action. The tutorial concludes with editing the Objective-C source code from section 2 and running with the new implementation.

## 1 Download, Install and Open an Xcode 6.1.1+ Version

### 1.1 Choose your version of Xcode

All versions of Xcode can be downloaded [here](https://developer.apple.com/downloads/). There are many other versions of Xcode available from Apple listed below (CMD + Click to open all downloads in a new window or tab).

[![Download Xcode](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%2011.23.53%20PM.png)](https://developer.apple.com/downloads/)

* If you are using Mavericks, you can use [Xcode 6.1.1](http://adcdownload.apple.com/Developer_Tools/xcode_6.1.1/xcode_6.1.1.dmg).

* If you are using Yosemite, you can use the lastest (as of 06/04/15) [Xcode 6.3.2](http://adcdownload.apple.com/Developer_Tools/Xcode_6.3.2/Xcode_6.3.2.dmg).


### 1.2 Install the dmg file

After downloading the dmg file, Install it by double clicking it.

![Install dmg containing Xcode](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-05%20at%2012.55.14%20AM.png)

Then drag the .app file into the Applications folder.

![Drag dmg to Applications](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-05%20at%2012.56.16%20AM.png)

### 1.3 Execute the Xcode 6.1.1+ Application

Once you can execute the Xcode 6.1.1+ file, it will prompt you to create/select a project.

![Create a project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/XCodeProjectCreation.png)


### 1.4 Create an Xcode 6.1.1+ project

When creating a project, keep in mind that it will hold all of your Objective-C source code.

![Create Xcode 6.1.1+ project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-05%20at%2012.03.37%20AM.png)

In this case we're going to choose the "Command Line Tool" project template.

## 2 Update Default Objective-C source code

### 2.1 Copy source code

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


### 2.2 Paste the source code

Highlighting the source code inside of main.m

![Highlight Default Source](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-05%20at%2012.22.47%20AM.png)

Paste over the default source code with the copied content from above.

![Paste Source](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-05%20at%2012.22.54%20AM.png)


### 2.3 Run the source code

Go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-05%20at%201.26.35%20AM.png)

You should get the following result:

       This program creates a yard to a specific size...
       The area of the yard is 0.0

## 3 Running the Application (As an Objective-C Programmer)

### 3.1 Edit the Source Code

Adding the following changes to the existing source code and you will get an output showing a Yard Area.

       double yardLength = 10.0, yardWidth = 10.0, yardArea = 0.0;
			
### 3.2 Run the edited source code

Go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-05%20at%201.26.35%20AM.png)

You should get the following result:

       This program creates a yard to a specific size...
       The area of the yard is 100.0
       