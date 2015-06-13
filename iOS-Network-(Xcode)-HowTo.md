## This MAC Guide describes how to run an iOS Network application using the Xcode IDE.
The version of iOS used in this guide is 7 (Runs on iPhone 4s, 5 and 6). The Server that the iOS Client application will connect to will be written in plain Java.

Prerequisites for this guide are HowTo:
* [Build a Objective-C Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)-HowTo)
* [Build an iOS Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo)
* [Design in Interface Builder (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo)

In this guide, you will be covering the following topics:
* [Set Up iOS Project](https://github.com/the-mac/Tool-Kit/wiki/iOS-Network-(Xcode)--HowTo#1-set-up-iOS-project)
* [Set up the Front End (UI Configuration)](https://github.com/the-mac/Tool-Kit/wiki/iOS-Network-(Xcode)--HowTo#2-set-up-the-front-end-ui-configuration)
* [Complete Front End (Control View States)](https://github.com/the-mac/Tool-Kit/wiki/iOS-Network-(Xcode)--HowTo#3-complete-front-end-control-view-states)
* [Complete Back End (Network Configuration)](https://github.com/the-mac/Tool-Kit/wiki/iOS-Network-(Xcode)--HowTo#4-complete-back-end-network-configuration)
* [Run Client application with Wifi Server](https://github.com/the-mac/Tool-Kit/wiki/iOS-Network-(Xcode)--HowTo#5-run-client-application-with-wifi-server)

The source code for this project can be found [here](https://github.com/the-mac/Tool-Kit/raw/master/MAC%20Guide%20-%20Networking/iOS%20Client.zip).

The guide concludes with an iOS Client that connects to a Java Server's TCP connection (ServerSocket).


## 1 Set Up iOS Project

### 1.1 Follow HowTo [Build an Objective-C Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)-HowTo)
Note: With this guide you can learn the basics of how to work with Xcode projects and some of its nifty features. 

The most relevant section is [#1 Download, Install and Open an Xcode 6.1.1+ Version](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)-HowTo#1-download-install-and-open-an-xcode-611-version), and the remaining sections help to familiarize with Xcode.

### 1.2 Create an iOS Project

Once you can execute the Xcode 6.1.1+ file, it will prompt you to create/select a project.

![Create a project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/XCodeProjectCreation.png)

Select the "Create a new Xcode Project" option. Then select under the iOS section "Application", next select "Single View Application".

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%202.31.35%20AM.png)

Finally provide an "App Name" in the box labeled Product Name and ensure the Language selected is "Swift" and the Devices set to iPhone.

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%202.22.43%20AM.png)

Click Next to move on to selecting a location for the Application source code.

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%202.25.10%20AM.png)


### 1.3 Set Up NetworkClient files

Rename the "ViewController" files to "NetworkClient" files, by right clicking on the @interface name "ViewController" inside of "ViewController.h" and select the Refactor -> Rename option.

![Refactor -> Rename](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%205.20.36%20PM.png)

It will prompt you that you will be changing the related files names as well.

![Refactor -> Rename](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%205.25.02%20PM.png)

Verify that the Story Board has a reference to the UIViewController class named "NetworkClient" in the File Inspector on the right.

![Create NetworkClient](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%2011.06.46%20AM.png)


Next create a new file by right clicking on the "iOS Client" Folder/Group.

![Create Communicator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/CreateiOSFile.png)

Select "Header File" as the type.

![Create Communicator.h](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%207.10.44%20PM.png)

Name that file "Communicator.h" and inside of the file paste the contents below:
	
	#ifndef iOS_Client_Communicator_h
	#define iOS_Client_Communicator_h
	
	#import <Foundation/Foundation.h>
	#include <ifaddrs.h>
	#include <arpa/inet.h>
	
	@class NetworkClient;
	@interface Communicator : NSObject <NSStreamDelegate> {
	@public
	    
	    NSString *host;
	    int port;
	}
	+ (NSString *)getLocalIpAddress;
	- (void)setup:(NetworkClient*) client;
	- (void)open;
	- (void)close;
	- (void)stream:(NSStream *)stream handleEvent:(NSStreamEvent)event;
	- (NSString *) readIn;
	- (void)writeOut:(NSString *)s;
	
	@end
	
	#endif


Next create another file by right clicking on the "iOS Client" Folder/Group.

![Create NetworkClient](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/CreateiOSFile.png)

Select "Objective-C File" as the type.

![Create NetworkClient](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%207.06.24%20PM.png)

Name that file "Communicator.m" and inside of the file paste the contents below:
	
	
	#import <Foundation/Foundation.h>
	#import "Communicator.h"
	#import "NetworkClient.h"
	
	CFReadStreamRef readStream;
	CFWriteStreamRef writeStream;
	
	NSInputStream *inputStream;
	NSOutputStream *outputStream;
	NetworkClient *networkClient;
	
	@implementation Communicator
	
	
	+ (NSString *)getLocalIpAddress {
	    
	    NSString *address = @"error";
	    struct ifaddrs *interfaces = NULL;
	    struct ifaddrs *temp_addr = NULL;
	    int success = 0;
	    // retrieve the current interfaces - returns 0 on success
	    success = getifaddrs(&interfaces);
	    if (success == 0) {
	        // Loop through linked list of interfaces
	        temp_addr = interfaces;
	        while(temp_addr != NULL) {
	            if(temp_addr->ifa_addr->sa_family == AF_INET) {
	                // Check if interface is en0 which is the wifi connection on the iPhone
	                if([[NSString stringWithUTF8String:temp_addr->ifa_name] isEqualToString:@"en0"]) {
	                    // Get NSString from C String
	                    address = [NSString stringWithUTF8String:inet_ntoa(((struct sockaddr_in *)temp_addr->ifa_addr)->sin_addr)];
	                    
	                }
	                
	            }
	            
	            temp_addr = temp_addr->ifa_next;
	        }
	    }
	    // Free memory
	    freeifaddrs(interfaces);
	    return address;
	    
	}
	
	- (void)setup :(NetworkClient*) client {
	    networkClient = client;
	    NSURL *url = [NSURL URLWithString:host];
	    
	    CFStreamCreatePairWithSocketToHost(kCFAllocatorDefault, (__bridge CFStringRef)[url host], port, &readStream, &writeStream);
	    
	    if(!CFWriteStreamOpen(writeStream)) {
	        
	        return;
	    }
	    
	    if(!CFReadStreamOpen(readStream)) {
	        
	        return;
	    }
	    
	    [self open];
	}
	
	- (void)open {
	    
	    inputStream = (__bridge NSInputStream *)readStream;
	    outputStream = (__bridge NSOutputStream *)writeStream;
	    
	    [outputStream setDelegate:self];
	    
	    [outputStream scheduleInRunLoop:[NSRunLoop currentRunLoop] forMode:NSDefaultRunLoopMode];
	    
	    [inputStream open];
	    [outputStream open];
	}
	
	- (void)close {
	    
	    [inputStream close];
	    [outputStream close];
	    
	    [outputStream removeFromRunLoop:[NSRunLoop currentRunLoop] forMode:NSDefaultRunLoopMode];
	    
	    [inputStream setDelegate:nil];
	    [outputStream setDelegate:nil];
	    
	    inputStream = nil;
	    outputStream = nil;
	}
	
	- (void)stream:(NSStream *)stream handleEvent:(NSStreamEvent)event {
	    
	    switch(event) {
	        case NSStreamEventHasSpaceAvailable: {
	            if(stream == outputStream) {
	                NSLog(@"outputStream is ready.\n\n");
	            }
	            
	            break;
	        }
	        default: {
	            NSLog(@"Stream is sending an Event: %ul", event);
	            if(event == NSStreamEventErrorOccurred) [networkClient disableConnection];
	            break;
	        }
	    }
	}
	
	- (void)writeOut:(NSString *)s {
	    NSString * output = [NSString stringWithFormat:@"%@\r\n",s];
	    uint8_t *buf = (uint8_t *)[output UTF8String];
	    
	    [outputStream write:buf maxLength:strlen((char *)buf)];
	}
	
	- (NSString *) readIn {
	    
	    int len;
	    uint8_t buffer[1024];
	    NSMutableString *total = [[NSMutableString alloc] init];
	    while (![inputStream hasBytesAvailable]) {}
	    [NSThread sleepForTimeInterval:0.1f];
	    while ([inputStream hasBytesAvailable]) {
	        len = [inputStream read:buffer maxLength:sizeof(buffer)];
	        if (len > 0) {
	            [total appendString: [[NSString alloc] initWithBytes:buffer length:len encoding:NSASCIIStringEncoding]];
	        }
	    }
	    
	    [self close];
	    
	    return total;
	}
	
	@end
	
These changes will provide the following directory structure:

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/PostNetworkClientRefactor.png)

Note: After adding the file above, you will need to add a reference to "disableConnection" inside NetworkClient.h (as a method declaration).

![Add disableConnection](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%204.21.53%20AM.png)

### 1.4 Follow HowTo [Build an iOS Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo)

Note: With this guide you can learn the basics of how to work with iOS Xcode projects and some of Xcode's nifty features. 

The most relevant section is [#3 Run sample implementation on Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#23-starting-simulator-and-running-uicatalog), and the remaining sections help to familiarize with iOS projects in Xcode.

### 1.5 Start Simulator and Run iOS Interfaces

The Simulators are ready to be started for the iOS Interfaces App, but you need to select which one you would like to use:

![Run Interfaces](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.15.47%20PM.png)

Go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.16.14%20PM.png)

The Interfaces Application running on the Simulator will currently look as follows:

![Running on Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%207.22.21%20PM.png)



## 2 Set up the Front End (UI Configuration)

When we created the project, XCode added a Main.storyboard file to our project. The StoryBoard contains the views for the ViewController class to display. Next, we will drag 5 UI elements onto the StoryBoard. These UI elements will consist of a "UITextView", 2 "UITextField"s and 2 "UIButton"s.

### 2.1 Follow HowTo [Design in Interface Builder (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo)
Note: With this guide you can learn the basics of how to work with Xcode Interface Builder and some of its nifty features.

The most relevant section is [#2 Creating User Interface (UI)](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo#2-creating-user-interface-ui), and the remaining sections help to familiarize with Interface Builder in Xcode.


### 2.2 Set up the NetworkClient (inside the Interface Builder)

We can find the first component in the library faster by typing "Text" in the search box.

![Examine Interface Builder](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%208.15.43%20PM.png)


We can then begin dragging the first element onto the IB, which will look as follows:

![Drag Text View](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%207.56.58%20PM.png)

Note: The Text View is lined up horizontally within the ViewController during the drag, and this will be very important in a later step.



Lastly, we can edit the first element's enabled property, which will looks as follows:

![Edit UITextView](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%208.06.18%20PM.png)

Note: The next few views will go above this view, so we'll place it lower on the screen and make sure to drag the bottom on to the container.

### 2.3 Adding Text Fields To Interface Builder Designer

We can find the second component in the library faster by typing "Text" in the search box. What you may also notice is that when clicking on the element in the library there is a note/documentation attached to components.

![Find Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2010.59.25%20PM.png)


We can now begin dragging the second element type onto the IB. After placing it on the top left we can drag it about half the width of the container, which will look as follows:

![Adding Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%208.38.36%20PM.png)


We will need two Text Fields, so we can now begin dragging the third element onto the IB and make sure its width is aligned to the first Text Field, which will initially look as follows:

![Adding Second Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%208.47.31%20PM.png)

### 2.4 Adding Buttons To Interface Builder Designer

The last components can also be searched for in the library by typing "Button" in the search box. Once found, we can begin dragging the last elements onto the IB, which will look as follows:

![Find Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%209.04.17%20PM.png)


We can now begin dragging the fourth element type onto the IB. After placing it on the top right we can drag it about half the width of the container, which will look as follows:

![Adding Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%208.53.35%20PM.png)


We will need two Buttons, so we can simply copy the last element (Using CMD + C) from the previous button creating the fifth element in the IB and this copy makes sure its width is the same as the first Button, which will initially look as follows:

![Adding Second Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%209.02.44%20PM.png)

We can double click and edit the second to last element's text to say "Connect" for the top right button, which will look as follows:

![Adding Second Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%209.12.38%20PM.png)

Edit the last element's text to say "Send" for the second button, which will look as follows:

![Adding Second Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%209.13.13%20PM.png)

Lastly, edit the first Text Field element's Placeholder text in the Identity Inspector to say "IP Address", which will look as follows after completing the edit:

![Placeholder for Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%209.24.50%20PM.png)

### 2.5 Follow HowTo [Design in Interface Builder (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo)

Note: With this guide you can learn the basics of how to work with Xcode's Interface Builder and some of Xcode's nifty features. 

The most relevant section is [#3 Converting UI To Universal](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo#3-converting-ui-to-universal), and the remaining sections help to familiarize with iOS projects in Xcode.


### 2.6 Adding Constraints

#### Adding Trailing Space Constraints with Control-Drag
In the case of the Buttons, Text Fields and the Text Views (below), we will Control-drag to the background (or container), to make the spacing between the view and the "Container Margin" a constraint:

![Button and the Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%2010.09.08%20PM.png)

Note: Here, we are dragging between the element and the container, to pin the element’s "Trailing Space" to the Container Margin.

![Button and the Text Field Constraint](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%2010.12.50%20PM.png)

Note: This Control-drag method is a quick, precise tool for creating a single constraint when you know exactly what type of constraint you want and where you want it.


#### Adding Remaining Trailing Space Constraints
In the case of the other Button and the Text View (below), we will again Control-drag to the background (or container), to make the spacing between the view and the "Container Margin" a constraint:

![Label and the Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%2010.35.33%20PM.png)

Once these operations are complete, all three views will be evenly spaced with "Trailing Space" to the Container Margin:

![Label and the Text Field Constraint](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%2010.38.14%20PM.png)

#### Adding Leading Space Constraints with Control-Drag
In the case of the Buttons, Text Fields and the Text Views (below), we will Control-drag to the background (or container), to make the spacing between the view and the "Container Margin" a constraint:

![Button and the Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%2010.56.39%20PM.png)

Note: Here, we are dragging between the element and the container, to pin the element’s "Leading Space" to the Container Margin.

![Button and the Text Field Constraint](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%2010.55.06%20PM.png)

Note: This Control-drag method is a quick, precise tool for creating a single constraint when you know exactly what type of constraint you want and where you want it.


#### Adding Remaining Leading Space Constraints
In the case of the Label and the Text Field (below), we will again Control-drag between elements, to make the spacing between them a constraint:

![Label and the Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%2010.51.40%20PM.png)

Once this operation is complete, all three views will be vertically spaced from each other:

![Label and the Text Field Constraint](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%2011.01.00%20PM.png)


#### Adding Remaining Spacing Constraints with Control-Drag
The fastest way to add a constraint is by holding down the Control key and dragging from a view on the canvas. You can Control-drag from an element to itself, to its container, or to another element.

In the case of the Button and the Text Field (below), we will Control-drag to another element, to make the spacing between them a constraint:

![Button and the Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%2011.06.11%20PM.png)

Note: Here, we are draging between two elements, to pin the element’s to each other vertically in the container.

![Button and the Text Field Constraint](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%2011.08.53%20PM.png)

Next we need to drag between each of the elements in Main.storyboard, to pin the element’s to each other vertically and horizontally in the container (similar to in the [Interface Builder Guide](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo#adding-spacing-constraints-with-control-drag)).

![Button and the Text Field Constraint](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%2011.12.43%20PM.png)


#### Adding Equal Width Constraint with Pin Menu
In the case of the Buttons and the Text Fields (below), we will Select the Pin Menu (on the bottom right), to make equal widths a constraint:

![Button and the Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%2011.30.27%20PM.png)

Note: This set of constraints completes the Network Client's Universal iOS design in IB.


### 2.7 Follow HowTo [Build an iOS Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo)

Note: With this guide you can learn the basics of how to work with iOS Xcode projects and some of Xcode's nifty features. 

The most relevant section is [#3 Run sample implementation on Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#23-starting-simulator-and-running-uicatalog), and the remaining sections help to familiarize with iOS projects in Xcode.

### 2.8 Restart the iOS Application

The Simulators are ready to be started for the iOS Interfaces App, but you need to select which one you would like to use:

![Run Interfaces](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.15.47%20PM.png)

Go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.16.14%20PM.png)

The "iOS Client" Application running on the iPad Air, iPhone 6 and iPhone 4S Simulators will look as follows:

![Running on Simulator](https://github.com/the-mac/Tool-Kit/blob/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%2011.54.46%20PM.png)


## 3 Complete Front End (Control View States)

### 3.0 Follow HowTo [Design in Interface Builder (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo)

Note: With this guide you can learn the basics of how to work with Xcode's Interface Builder and some of Xcode's nifty features. 

The most relevant section is [#4 Connecting UI To Source Code](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo#4-connecting-ui-to-source-code), and the remaining sections help to familiarize with iOS projects in Xcode.

### 3.1 Creating IBOutlets
Our first step to connecting the UI (View) to the Source (Controller), is to create Outlets to the droppedText (UITextField) and dropZone (UILabel) IB components. In .swift and .m source files for Swift and Objective-C applications (respectively) an Outlet can also be created simply by Control-Dragging from a component in IB to the source file:

![Adding Outlets](https://github.com/the-mac/Tool-Kit/blob/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-11%20at%203.22.28%20PM.png)
    
After making the connections, the source will have the following references:

    //INSIDE OF NetworkClient.h
    @property (weak, nonatomic) IBOutlet UITextView * text;
    @property (weak, nonatomic) IBOutlet UITextField * msgBox;
    @property (weak, nonatomic) IBOutlet UITextField * ipBox;
    @property (weak, nonatomic) IBOutlet UIButton * connect;
    @property (weak, nonatomic) IBOutlet UIButton * send;

At this point we will need the following Constants from here on out:
	
	#define connectID 1232
	#define sendID 1233
	#define ipBoxID 1234
	#define ipHintID 1134
	#define msgBoxID 1235
	#define textID 1236
	#define appendTextID 1237
	#define msgBoxHintID 1238
	
Note: We can place these Constants above or below the properties created above (for organization) in the NetworkClient.h file.

### 3.2 Completing the view states management for the application

Adding the following two methods enhances your application, resulting in more control of app UI states (and cleaner code for beginner iOS Developers to use).
	
	/** References all views that have text changes (e.g, text.setText("some text")).
	 * @param view the id for the view to be changed
	 * @param content the data to be sent to the view
	 **/
	- (void) setText:(int) view with:(NSString*) content
	{
	    switch(view)
	    {
	        case ipBoxID: [self.ipBox setText:content]; break;
	        case ipHintID: [self.ipBox setPlaceholder:content]; break;
	        case msgBoxID: [self.msgBox setText:content]; break;
	        case textID: [self.text setText:[content stringByAppendingString:@"\n\n"]]; break;
	        case appendTextID: [self.text setText:[NSString stringWithFormat:@"%@%@\n\n",self.text.text,content]]; break;
	        case msgBoxHintID: [self.msgBox setPlaceholder:content]; break;
	    }
	}
	
	/**
	 * References all views that have boolean changes (e.g, ipBox.setEnabled(true)).
	 * @param view the id for the view to be changed
	 * @param value the boolean value to be sent to the view
	 * */
	- (void) setValues:(int) view with:(BOOL) value
	{
	    switch(view)
	    {
	        case ipBoxID: [self.ipBox setEnabled:value]; break;
	        case msgBoxID: [self.msgBox setEnabled:value]; break;
	        case sendID: [self.send setEnabled:value]; break;
	        case connectID: self.connect.selected = value; break;
	    }
	}
	
To complete the UI design, you will need to set the msgBox EditText and send Button enabled properties to false. This allows the sending of a message when connected, but excludes errors of when not connected.

![Edit UITextView](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-12%20at%208.06.18%20PM.png)


### 3.3 Set up all views for the application

Using the setUpAllViews method allows for the assignment of all the UI object data in one place. The UI objects have outlets to the views that were drug onto the Interface Builder file (e.g., UITextView, UITextField and UIButton).
	
	
	#import "NetworkClient.h"
	
	@interface NetworkClient ()
	
	@end
	
	@implementation NetworkClient
	NSString* ipAddress;
	
	- (void)viewDidAppear:(BOOL)animated {
	    [super viewDidAppear:animated];
	    [self setUpAllViews];
	}
	
	- (void)setUpAllViews {
	    
	    [self.connect setTitle:@"Connect" forState:UIControlStateNormal];
	    [self.connect setTitle:@"Disconnect" forState:UIControlStateSelected];
	    
	    if([ipAddress isEqualToString:@"error"]) {
	        [self setText:ipHintID with: @"Check Wifi"];
	        [self setValues:ipBoxID with:false];
	    }
	    else {
	        [self setText:ipBoxID with: ipAddress];
	        [self setValues:ipBoxID with:true];
	    }
	    
	    [self setText:textID with: @"To start the client press the connect button"];
	    [self setValues:msgBoxID with:false];
	    [self setValues:sendID with:false];
	}
	
	@end
	

### 3.4 Creating an IBAction
Our second step to connecting the UI (View) to the Source (Controller), is to create an Action. In .swift and .m source files for Swift and Objective-C applications (respectively) an Action can be created simply by Control-Dragging from a component in IB to the source file:

![Adding Actions](https://github.com/the-mac/Tool-Kit/blob/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-13%20at%2012.35.50%20AM.png)

The second step to creating this action is to declare its properties:

![Adding Action Properties](https://github.com/the-mac/Tool-Kit/blob/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-13%20at%2012.36.49%20AM.png)

Note: In this case we name the Action "onClick", and notice that we choose to make the Connection type "Action" and set the Arguments to "None".

The source addition will look as follows:

    - (IBAction)onClick { //INSIDE OF NetworkClient.m
    	...
    }


Note: You may also notice that the Action that is generated is accompanied by a marker on the left. This marker (or dot) tells us that the marked item is connected to IB.

![Action Marker](https://github.com/the-mac/Tool-Kit/blob/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-13%20at%2012.39.16%20AM.png)

Lastly, we need to test whether the button state can be controlled. Next we will change the state of the Button and view the state changes on the Simulator.

The source changes will look as follows:

    - (IBAction)onClick { //INSIDE OF NetworkClient.m
    	
    	//  TOGGLE THE STATE/TEXT FOR BUTTON
    	self.connect.selected = !self.connect.selected;
    }


### 3.5 Follow HowTo [Build an iOS Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo)

Note: With this guide you can learn the basics of how to work with iOS Xcode projects and some of Xcode's nifty features. 

The most relevant section is [#3 Run sample implementation on Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#23-starting-simulator-and-running-uicatalog), and the remaining sections help to familiarize with iOS projects in Xcode.

### 3.6 Start Simulator and Run iOS Interfaces

The Simulators are ready to be started for the iOS Interfaces App, but you need to select which one you would like to use:

![Run Interfaces](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.15.47%20PM.png)

Go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.16.14%20PM.png)

Note: This change will help with determining whether we are connected to the WiFi Network or not, and will look as follows:

![Toggle Connect](https://github.com/the-mac/Tool-Kit/blob/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-13%20at%2012.42.26%20AM.png)


## 4 Complete Back End (Network Configuration)
The following methods are to be added to the NetworkClient.m file to allow for Wifi Network connectivity. There also needs to be a property reference to the mCommunicator object inside of the NetworkClient.h file similar to the following:

	@property (strong, retain) Communicator *mCommunicator;
	
### 4.1 Set up I/O Streams

The Input and Output set up method needed to send data to the Server.

	
	- (void)setUpIOStreams {
	    NSLog(@"setUpIOStreams");
	    
	    self.mCommunicator = [[Communicator alloc] init];
	    
	    self.mCommunicator->host = [NSString stringWithFormat:@"http://%@",self.ipBox.text];
	    self.mCommunicator->port = 8888;
	    
	    [self.mCommunicator setup: self];
	    
	}

    
### 4.3 Enable the socket connection

This serves as an on switch to the server connection. The methods setText and setValues are used here to set up the application's connected state.
	
	- (void)enableConnection {
	    @try {
	        if(self.mCommunicator == nil) [self setUpIOStreams];
	        
	        [self setText:textID with:[NSString stringWithFormat:@"%@%@",@"Device's IP Address: ",ipAddress]];
	        [self setText:appendTextID with:[NSString stringWithFormat:@"%@%@",@"Server's IP Address: ",self.ipBox.text]];
	        [self setText:msgBoxHintID with: @"Say something..."];
	        [self setText:appendTextID with: @"Enter your message then press the send button"];
	        
	        [self setValues:sendID with:true];
	        [self setValues:msgBoxID with:true];
	        [self setValues:ipBoxID with:false];
	        
	    } @catch (NSException * e) {
	        [self setValues:connectID with:false];
	    }
	}
	
	
### 4.4 Disable the socket connection

This serves as an off switch to the server connection. The methods setText and setValues are used here to set up the application's disconnected state.
	
	- (void) disableConnection
	{
	    if(self.mCommunicator != nil)
	    {
	        @try {
	            [self.mCommunicator close];
	            self.mCommunicator = nil;
	        } @catch (NSException * e) {}
	        
	    }
	    
	    [self setText:textID with:@"Press the connect button to start the client"];
	    [self setText:msgBoxID with: @""];
	    [self setText:msgBoxHintID with: @""];
	    
	    [self setValues:ipBoxID with:true];
	    [self setValues:msgBoxID with:false];
	    [self setValues:sendID with:false];
	    [self setValues:connectID with:false];
	}

### 4.5 Send the data over the Socket connection

The mCommunicator reference internally uses NSOutputStream object (outputStream) to send messages. The NSInputStream object (inputStream) reads in a line from the server connection. The methods setText and setValues are used here to set up the application's sending state, which resets to the disconnected state if the app is not able to send.
	
	- (IBAction)sendDatOverConnection
	{
	    NSString * sentence = [self.msgBox.text stringByAppendingString:@"\r\n"];
	    [self setText:msgBoxID with: @""];
	    @try {
	        
	        if(self.mCommunicator == nil) [self setUpIOStreams];
	        [self.mCommunicator writeOut:sentence];
	        
	        NSString *modifiedSentence = [self.mCommunicator readIn];
	        self.mCommunicator = nil;
	        
	        sentence = [NSString stringWithFormat:@"%@%@%@%@",@"OUT TO SERVER: ",sentence, @"\nIN FROM SERVER: ", modifiedSentence];
	        
	    } @catch (NSException *e) {
	        
	        [self setValues:ipBoxID with:true];
	        [self setValues:connectID with:false];
	        [self setValues:sendID with:false];
	        [self setValues:msgBoxID with:false];
	    }
	    
	    [self setText:appendTextID with: sentence];
	    [self.msgBox endEditing:YES];
	}

### 4.6 Set Up onClick State Management

The following method allows the user to manage the UI/Connection states for the NetworkClient.

When the user clicks the connect button it toggles between the enableConnection and disableConnection methods, and when the user is able to send a message it calls to the sendDataOverConnection method.
	
	- (IBAction)onClick {
	    
	    //  TOGGLE THE STATE/TEXT FOR BUTTON
	    self.connect.selected = !self.connect.selected;
	    
	    //  TOGGLE THE STATE FOR CONNECTION
	    if(self.connect.selected)
	        [self enableConnection];
	    else
	        [self disableConnection];
	}

The following method allows the user to manage the UI/Send states for the NetworkClient.

When the user is allowed to click the Send button it calls to the sendDatOverConnection method.
	
	- (IBAction)sendDatOverConnection
	{
	    NSString * sentence = [self.msgBox.text stringByAppendingString:@"\r\n"];
	    [self setText:msgBoxID with: @""];
	    @try {
	        
	        if(self.mCommunicator == nil) [self setUpIOStreams];
	        [self.mCommunicator writeOut:sentence];
	        
	        NSString *modifiedSentence = [self.mCommunicator readIn];
	        self.mCommunicator = nil;
	        
	        sentence = [NSString stringWithFormat:@"%@%@%@%@",@"OUT TO SERVER: ",sentence, @"\nIN FROM SERVER: ", modifiedSentence];
	        
	    } @catch (NSException *e) {
	        
	        [self setValues:ipBoxID with:true];
	        [self setValues:connectID with:false];
	        [self setValues:sendID with:false];
	        [self setValues:msgBoxID with:false];
	    }
	    
	    [self setText:appendTextID with: sentence];
	    [self.msgBox endEditing:YES];
	}

Note: This method is an IBAction method, and at this point we have not connected to an IB component. We can do this by Control-dragging from the send Button to the sendDatOverConnection method like follows:

![Run iOS Client](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-13%20at%201.16.29%20AM.png)

## 5 Run Client application with Wifi Server

### 5.1 Follow HowTo [Build a Java Server Application (in Eclipse)](https://github.com/the-mac/Tool-Kit/wiki/Java-Server-(Eclipse)---HowTo)

Note: With this guide you can learn the basics of how to run Java TCP Server projects and some other nifty features. The Server is also written in Java source, but runs on a regular [Java Virtual Machine (JVM)](http://en.wikipedia.org/wiki/Java_virtual_machine) instead of Android's [Dalvik Virtual Machine](http://en.wikipedia.org/wiki/Dalvik_(software)). This TCP Server implementation has the following features:  

* Initializes the ServerSocket on port 8888, and retrieves the Server's IP Address.
* Calls the accept() method and waits for the client to connect to the socket.
* Retrieves the socket's input/output streams and opens a reader/writer on them.
* Communicates using the I/O Streams via client by reading/writing from/to socket.


### 5.2 Follow HowTo [Run sample implementation on Actual Device](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#3-run-sample-implementation-on-actual-device)
Note: With this guide you can learn the basics of how to run iOS Xcode projects on an actual hardware device and some other nifty features.

All sections are relevant because of how Apple devices are set up for Developers, but if you already have a registered device then [#3.5 Run UICatalog sample on Device](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#35-run-uicatalog-sample-on-device) is most relevant.


### 5.3 Run Client application on Device
The device is now ready to be started for the iOS Client App, but you need to select it from the device list:

![Run iOS Client](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%201.40.16%20PM.png)

The device is now ready for the iOS Client App, so you can go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.16.14%20PM.png)

The iOS Client Application running on the device will look as follows:

![Running on Device](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/IMG_0002.PNG)


Note: The IP Address that shows in the ipBox after starting the client is the client's IP Address. With both the Client and Server on the same Wifi Network the IP Address prefix (i.e, 192.168.5.* OR 10.0.0.*) will be the same.


After connecting the to the [Java Server](https://github.com/the-mac/Tool-Kit/wiki/Java-Server-(Eclipse)---HowTo) and sending a message, the iOS Client running on the device will look as follows:

![Running on Device](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/IMG_0002.PNG)

To complete the Client/Server guide follow HowTo [Build a Java Server Application (in Eclipse)](https://github.com/the-mac/Tool-Kit/wiki/Java-Server-(Eclipse)---HowTo)

Once again, the source code for this project can be found [here](https://github.com/the-mac/Tool-Kit/raw/master/MAC%20Guide%20-%20Networking/iOS%20Client.zip).