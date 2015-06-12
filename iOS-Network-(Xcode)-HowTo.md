## This MAC Guide describes how to run an iOS Network application using the Xcode IDE.
The version of iOS used in this guide is 2.3.3 - Level 10 (Gingerbread to simplify Network calls). The Server that the iOS Client application will connect to will be written in plain Objective-C.

Prerequisites for this guide are HowTo:
* [Build a Objective-C Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)-HowTo)
* [Build an iOS Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo)
* [Design in Interface Builder (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo)

In this guide, you will be covering the following topics:
* [Set Up iOS Project](https://github.com/the-mac/Tool-Kit/wiki/iOS-Network-(Xcode)--HowTo#1-set-up-iOS-project)
* [Run the template project on an Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-Network-(Xcode)--HowTo#2-run-the-template-project-on-an-Simulator)
* [Set up the Front End (UI Configuration)](https://github.com/the-mac/Tool-Kit/wiki/iOS-Network-(Xcode)--HowTo#3-set-up-the-front-end-ui-configuration)
* [Run the Front End project on an Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-Network-(Xcode)--HowTo#4-run-the-front-end-project-on-an-Simulator)
* [Complete Front End (Control View States)](https://github.com/the-mac/Tool-Kit/wiki/iOS-Network-(Xcode)--HowTo#5-complete-front-end-control-view-states)
* [Complete Back End (Network Configuration)](https://github.com/the-mac/Tool-Kit/wiki/iOS-Network-(Xcode)--HowTo#6-complete-back-end-network-configuration)
* [Run Client application with Wifi Server](https://github.com/the-mac/Tool-Kit/wiki/iOS-Network-(Xcode)--HowTo#7-run-client-application-with-wifi-server)

The source code for this project can be found [here](https://github.com/the-mac/Tool-Kit/raw/master/MAC%20Guide%20-%20Networking/iOS%20Client.zip).

The guide concludes with an iOS Client that connects to a Java Server's TCP connection (ServerSocket).


## 1 Set Up iOS Project

### 1.1 Create an iOS Project

Once you can execute the Xcode 6.1.1+ file, it will prompt you to create/select a project.

![Create a project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/XCodeProjectCreation.png)

Select the "Create a new Xcode Project" option. Then select under the iOS section "Application", next select "Single View Application".

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%202.31.35%20AM.png)

Finally provide an "App Name" in the box labeled Product Name and ensure the Language selected is "Swift" and the Devices set to iPhone.

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%202.22.43%20AM.png)

Click Next to move on to selecting a location for the Application source code.

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%202.25.10%20AM.png)


### 1.2 Set Up NetworkClient files

Rename the "ViewController" files to "NetworkClient" files, by right clicking on the @interface name "ViewController" inside of "ViewController.h" and select the Refactor -> Rename option.

![Refactor -> Rename](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%2011.05.14%20AM.png)

It will prompt you that you will be changing the related files names as well.

![Refactor -> Rename](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%2011.05.19%20AM.png)

Verify that the Story Board has a reference to the UIViewController class named "NetworkClient" in the File Inspector on the right.

![Create NetworkClient](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%2011.06.46%20AM.png)


Next create a file by right clicking on the "iOS Client" Folder/Group.

![Create NetworkClient](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/CreateiOSFile.png)

Name that file "Communicator.h" and inside of the file paste the contents below:
	
	#ifndef AClient_Communicator_h
	#define AClient_Communicator_h
	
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
	            NSLog(@"Stream is sending an Event: %i", event);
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


### 1.3 Follow HowTo [Build an iOS Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo)

Note: With this guide you can learn the basics of how to work with iOS Xcode projects and some of Xcode's nifty features. 

The most relevant section is [#3 Run sample implementation on Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#23-starting-simulator-and-running-uicatalog), and the remaining sections help to familiarize with iOS projects in Xcode.

### 1.4 Start Simulator and Run iOS Interfaces

The Simulators are ready to be started for the iOS Interfaces App, but you need to select which one you would like to use:

![Run Interfaces](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.15.47%20PM.png)

Go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.16.14%20PM.png)

The Interfaces Application running on the Simulator will currently look as follows:

![Running on Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.17.33%20PM.png)



## 2 Set up the Front End (UI Configuration)

When we created the project, XCode added a Main.storyboard file to our project. The StoryBoard contains the views for the ViewController class to display. If you click on this Main.storyboard file, XCode will change the Editor Area to the Interface Builder Designer:

![Examine Interface Builder](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2010.45.40%20PM.png)

Note: On the right hand side of Xcode and IB is the Identity Inspector. You may notice the reference  to the Main.storyboard is the name of the currently selected Storyboard. At the bottom of the Identity Inspector is the library of Views/Components that can be added to the Storyboard. Soon, you will drag 3 UI elements onto the StoryBoard. These UI elements will consist of a "UITextView", 2 "UITextField"s and 2 "UIButton"s.

### 2.1 Follow HowTo [Design in Interface Builder (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo)
Note: With this guide you can learn the basics of how to work with Xcode Interface Builder and some of its nifty features.

The most relevant section is [#2 Creating User Interface (UI)](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo#2-creating-user-interface-ui), and the remaining sections help to familiarize with Interface Builder in Xcode.


### 2.2 Set up the NetworkClient (inside the Interface Builder)

We can find the first component in the library faster by typing "Text" in the search box.

![Examine Interface Builder](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2010.58.33%20PM.png)


We can then begin dragging the first element onto the IB, which will look as follows:

![Examine Interface Builder](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2010.56.36%20PM.png)

Note: The Text View is lined up horizontally within the ViewController during the drag, and this will be very important in a later step.



Lastly, we can double click and edit the first element's text to say "All text will be dropped here", which will initially look as follows:

![Edit UITextView](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2010.57.05%20PM.png)

### 2.3 Adding Text Fields To Interface Builder Designer

We can find the second component in the library faster by typing "Text" in the search box. What you may also notice is that when clicking on the element in the library there is a note/documentation attached to components.

![Find Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2010.59.25%20PM.png)


We can now begin dragging the second element onto the IB, which will look as follows:

![Adding Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2011.01.10%20PM.png)


We will need two Text Fields, so we can now begin dragging the third element onto the IB, which will look as follows:

![Adding Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2011.01.10%20PM.png)

Note: The Text Field is also lined up horizontally within the ViewController during the drag, but this time we make sure the Text Field is the same width as the Label with the note, by dragging the right edge to align with the right edge of the Label.



### 2.4 Adding Buttons To Interface Builder Designer

The last components can also be searched for in the library by typing "Button" in the search box. Once found, we can begin dragging the last elements onto the IB, which will look as follows:

![Examine Interface Builder](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2011.01.46%20PM.png)

Note: The Buttons will also be lined up horizontally within the ViewController, but this time we make sure the Buttons are the same width as the Text Field. We do this by dragging the right edge to align with the right edge of the Text Field, which would look as follows:

![Examine Interface Builder](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2011.01.55%20PM.png)


Lastly, we can double click and edit the last element's text to say "Send", which will look as follows:

![Send Text](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2011.02.12%20PM.png)




--------
![Set up the NetworkClient xib](#)

Select an UIEditText from the Object Library to the Xib file.

![Drag UIEditText out to XIB](#)

Select an UIBUtton from the Object Library to the Xib file.

![Drag UIBUtton out to XIB](#)

Select an UIEditText from the Object Library to the Xib file.

![Drag UIEditText out to XIB](#)

Select an UIBUtton from the Object Library to the Xib file.

![Drag UIBUtton out to XIB](#)

Select an UITextView from the Object Library to the Xib file.

![Drag UITextView out to XIB](#)

The Xib files are normally embedded in the "Main.storyboard" file of the iOS project.

Note: While "Main.storyboard" will contain default ViewController Xib files, they can also contain custom ViewController Xib files. Also, in Objective-C you can access the Xib files anywhere in your application, including other Storyboards or Applications, which makes them high reusable.
	
### 2.2 Open XML Layout File
The iOS SDK allows you to define certain artifacts, e.g. strings and UI components, in two ways. One is via a rich editor and the other is directly via XML. The following description uses the rich UI but for validation purposes also lists the XML. You can switch between them by clicking on the tabs on the lower part of the editor. Open "res/layout/main.xml" in the Package Explorer.

Add the first view (a TextView) to your LinearLayout from the “Palette” view. First, select Text Fields and locate “Plain Text” in the “Palette” view. Drag this object onto the main Linear Layout (orange section) to create our first text field.

In the Graphical Layout for main.xml, right-click on the TextView object then select Edit on the context menu to change the text to the connect_prompt string resource.

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/shot_1_5.png)

Now select the Palette “Layouts” section and drag 2 “Linear Layout (Horizontal)” objects onto the existing Linear Layout (above the TextView). Verify there are two LinearLayout views are there by selecting the main.xml tab at the bottom. The file will look as follows:

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/shot_2_2.png)


### 3.3 Add Remaining UI Elements
Select "res/layout/main.xml" and open the iOS editor via a double-click. This editor allows you to create the UI via drag and drop or via the XML source code. You can switch between both representations via the tabs at the bottom of the editor. For changing the position and grouping elements you can use the outline view as well.

The following shows a screenshot of the Palette view from which you can drag and drop new UI elements into your layout. Please note that the "Palette" view changes frequently so your view of it might be a bit different.

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/shot_2_1.png)

From the “Palette” view, select Text Fields and locate “Plain Text”. Drag this onto the first Linear Layout (orange section) to create a text input field. Next, from the “Palette” view, select Form Widgets and locate “Toggle Button”. Drag this onto the same Linear Layout (first orange section) to create a toggle button. Then, Right click on the Toggle button and select LayoutHeight and choose the Match Parent option.

Now click on the “Palette” view, select Text Fields and locate “Plain Text”. Drag this onto the second Linear Layout (orange section) to create a text input field. Next, from the “Palette” view, select Form Widgets and locate “Button”. Drag this onto the same Linear Layout (second orange section) to create a button.

The result should look like the following:

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/shot_2_1_2.png)

Switch to the "main.xml" view and verify that your XML looks like the following.
	
	<?xml version="1.0" encoding="utf-8"?>
	<LinearLayout xmlns:iOS="http://schemas.iOS.com/apk/res/iOS"
	    iOS:layout_width="match_parent"
	    iOS:layout_height="match_parent"
	    iOS:orientation="vertical" >
	
	    <LinearLayout
	        iOS:id="@+id/linearLayout1"
	        iOS:layout_width="match_parent"
	        iOS:layout_height="wrap_content"
	        iOS:orientation="horizontal" >
	
	        <EditText
	            iOS:layout_width="fill_parent"
	            iOS:layout_height="wrap_content"
	            iOS:layout_weight="1" >
	
	            <requestFocus />
	        </EditText>
	
	        <ToggleButton
	            iOS:layout_width="fill_parent"
	            iOS:layout_height="match_parent"
	            iOS:layout_weight="1" />
	    </LinearLayout>
	
	    <LinearLayout
	        iOS:id="@+id/linearLayout2"
	        iOS:layout_width="match_parent"
	        iOS:layout_height="wrap_content" >
	
	        <EditText
	            iOS:layout_width="fill_parent"
	            iOS:layout_height="wrap_content"
	            iOS:layout_weight="1" />
	
	        <Button
	            iOS:layout_width="fill_parent"
	            iOS:layout_height="wrap_content"
	            iOS:layout_weight="1" />
	    </LinearLayout>
	    
	    <TextView
	        iOS:layout_width="fill_parent"
	        iOS:layout_height="wrap_content"
	        iOS:text="@string/hello" />
	
	</LinearLayout>
	

### 3.4 Edit UI properties
If you select a UI element you can change its properties via the properties view. Most of the properties can be changed via the right mouse menu. You can also edit properties of fields directly in XML. Typically you change properties directly in the XML file as this is much faster. But the right mouse functionality is nice if you are searching for a specific property.

We will change the initial text for the ToggleButton to the connected string.xml connect resource. Right click on the ToggleButton view and select the Edit Text option, then set textOff as the connect string resource. Then set textOn as the disconnect string resource. We have now set the ToggleButton states to connect and disconnect when clicking the toggle button.

Now use the right mouse click on the first EditText object to assign the "ip_address" string attribute to its "Edit Hint" property. After clicking the view you will be presented with the string resource options, select the ip_address resources through the context menu.

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/shot_2_6.png)

Now set the "send" string attribute to the second Button.

From now on I assume you are able to use the properties menu on the UI elements, but you can also edit the XML file or modify the properties via right mouse click as well.


	<?xml version="1.0" encoding="utf-8"?>
	<LinearLayout xmlns:iOS="http://schemas.iOS.com/apk/res/iOS"
	    iOS:layout_width="match_parent"
	    iOS:layout_height="match_parent"
	    iOS:orientation="vertical" >
	
	    <LinearLayout
	        iOS:id="@+id/linearLayout1"
	        iOS:layout_width="match_parent"
	        iOS:layout_height="wrap_content"
	        iOS:orientation="horizontal" >
	
	        <EditText
	            iOS:id="@+id/ipBox"
	            iOS:layout_width="fill_parent"
	            iOS:layout_height="wrap_content"
	            iOS:layout_weight="1"
	            iOS:hint="@string/ip_address" >
	
	            <requestFocus />
	        </EditText>
	
	        <ToggleButton
	            iOS:id="@+id/connect"
	            iOS:layout_width="fill_parent"
	            iOS:layout_height="match_parent"
	            iOS:layout_weight="1"
	            iOS:textOn="@string/disconnected"
	            iOS:textOff="@string/connected" />
	    </LinearLayout>
	
	    <LinearLayout
	        iOS:id="@+id/linearLayout2"
	        iOS:layout_width="match_parent"
	        iOS:layout_height="wrap_content" >
	
	        <EditText
	            iOS:id="@+id/msgBox"
	            iOS:layout_width="fill_parent"
	            iOS:layout_height="wrap_content"
	            iOS:enabled="false"
	            iOS:layout_weight="1" />
	
	        <Button
	            iOS:id="@+id/send"
	            iOS:layout_width="fill_parent"
	            iOS:layout_height="wrap_content"
	            iOS:enabled="false"
	            iOS:layout_weight="1"
	            iOS:text="@string/send" />
	    </LinearLayout>
	   
	    <TextView
	        iOS:id="@+id/text"
	        iOS:layout_width="fill_parent"
	        iOS:layout_height="wrap_content"
	        iOS:text="@string/connect_prompt" />
	
	</LinearLayout>
	
	
	
## 4 Run the Front End project on an Simulator


### 4.1 Restart the iOS Application
The most relevant pre-requisite you will need here is [#3 Run sample implementation on Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)--HowTo#3-run-sample-implementation-on-Simulator), and the remaining sections help to familiarize with iOS projects in Xcode.

Select your project, right click on it, Run-As-> iOS Application and be patient, because the Simulator starts up very slowly. You should get the following result:

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/shot_2_7.png)



## 5 Complete Front End (Control View States)


### 5.1 Set up all views for the application

Using the setUpAllViews method allows for the assignment of all the UI object references in one place. The UI objects can be mapped to the views that were drug onto the main.xml file (e.g., TextView, EditText, ToggleButton and more).
	
	package us.the.mac.networking;
	
	import iOS.app.Activity;
	import iOS.os.Bundle;
	import iOS.view.View;
	import iOS.widget.Button;
	import iOS.widget.EditText;
	import iOS.widget.TextView;
	import iOS.widget.Toast;
	import iOS.widget.ToggleButton;
	
	public class NetworkClient extends Activity{
	   
	    // Used to reference UI elements of main.xml
	    private TextView text;
	    private EditText msgBox;
	    private EditText ipBox;
	    private ToggleButton connect;
	    private Button send;
	   
	    /** Creates all UI Elements and reference them locally.*/
	    private void setUpAllViews(int layout)
	    {
	        // layout serves as the reference id for main.xml
	        setContentView(layout);
	       
	        text = (TextView) findViewById(R.id.text);
	        msgBox = (EditText) findViewById(R.id.msgBox);
	        ipBox =  (EditText) findViewById(R.id.ipBox);
	       
	        connect = (ToggleButton) findViewById(R.id.connect);
	        send = (Button) findViewById(R.id.send);	       
	    }
	   
	    /** Called when the activity is first created. */
	    @Override
	    public void onCreate(Bundle savedInstanceState) {
	        super.onCreate(savedInstanceState);
	        setUpAllViews(R.layout.main);
	    }
	}


### 5.2 Add Button listener to application (through Objective-C code)

The "implements OnClickListener", "connect.setOnClickListener" and "public void onClick" portions below allow for button interaction.

	
	package us.the.mac.networking;
	
	import iOS.app.Activity;
	import iOS.os.Bundle;
	import iOS.view.View;
	import iOS.view.View.OnClickListener;
	import iOS.widget.Button;
	import iOS.widget.EditText;
	import iOS.widget.TextView;
	import iOS.widget.Toast;
	import iOS.widget.ToggleButton;
	
	public class NetworkClient extends Activity implements OnClickListener {
	   
	    // Used to reference UI elements of main.xml
	    private TextView text;
	    private EditText msgBox;
	    private EditText ipBox;
	    private ToggleButton connect;
	    private Button send;
	   
	    /** Creates all UI Elements and reference them locally.*/
	    private void setUpAllViews(int layout)
	    {
	        // layout serves as the reference id for main.xml
	        setContentView(layout);
	       
	        text = (TextView) findViewById(R.id.text);
	        msgBox = (EditText) findViewById(R.id.msgBox);
	        ipBox =  (EditText) findViewById(R.id.ipBox);
	       
	        connect = (ToggleButton) findViewById(R.id.connect);
	        send = (Button) findViewById(R.id.send);
	       
	        connect.setOnClickListener(this);
	    }
	   
	    /** Called when the activity is first created. */
	    @Override
	    public void onCreate(Bundle savedInstanceState) {
	        super.onCreate(savedInstanceState);
	        setUpAllViews(R.layout.main);
	    }
	
	    /** Manages all button clicks from the screen */
	    @Override
	    public void onClick(View v) {
	        Toast.makeText(this, ipBox.getText(), Toast.LENGTH_LONG).show();
	    }
	}


### 5.3 Restart the iOS Application
The most relevant pre-requisite is [#3 Run sample implementation on Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)--HowTo#3-run-sample-implementation-on-Simulator), and the remaining sections help to familiarize with iOS projects in Xcode.

Select your project, right click on it, Run-As-> iOS Application and be patient, because the Simulator starts up very slowly. With the new changes you can now input anythting you like into the ipBox EditText. The iOS Application will now allow you to click on the Connect Button and show the contents of the ipBox as a Toast (Pop-Up). You should get the result in following image:

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/shot_3_1.png)


### 5.4 Add Button listener to application (through xml code)

Here is where you can do the same as Section 5.2, but with one added line of code in the main.xml file and no reference to an OnClickListener in Objective-C code.
	
	package us.the.mac.networking;
	
	import iOS.app.Activity;
	import iOS.os.Bundle;
	import iOS.view.View;
	import iOS.widget.Button;
	import iOS.widget.EditText;
	import iOS.widget.TextView;
	import iOS.widget.Toast;
	import iOS.widget.ToggleButton;
	
	public class NetworkClient extends Activity{
	   
	    // Used to reference UI elements of main.xml
	    private TextView text;
	    private EditText msgBox;
	    private EditText ipBox;
	    private ToggleButton connect;
	    private Button send;
	   
	    /** Creates all UI Elements and reference them locally.*/
	    private void setUpAllViews(int layout)
	    {
	        // layout serves as the reference id for main.xml
	        setContentView(layout);
	       
	        text = (TextView) findViewById(R.id.text);
	        msgBox = (EditText) findViewById(R.id.msgBox);
	        ipBox =  (EditText) findViewById(R.id.ipBox);
	       
	        connect = (ToggleButton) findViewById(R.id.connect);
	        send = (Button) findViewById(R.id.send);
	       
	    }
	   
	    /** Called when the activity is first created. */
	    @Override
	    public void onCreate(Bundle savedInstanceState) {
	        super.onCreate(savedInstanceState);
	        setUpAllViews(R.layout.main);
	    }
	
	    /** Manages all button clicks from the screen */
	    @Override
	    public void onClick(View v) {
	        Toast.makeText(this, ipBox.getText(), Toast.LENGTH_LONG).show();
	    }
	}

In the case of the onClick method in NetworkClient.Objective-C, if you use the main.xml file instead to reference the click you minimize the code from three added lines in NetworkClient to one added line in main.xml.

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/shot_3_2.png)

Here is main.xml file with the addition of the onClick property on the "connect" ToggleButton:
	
	<?xml version="1.0" encoding="utf-8"?>
	<LinearLayout xmlns:iOS="http://schemas.iOS.com/apk/res/iOS"
	    iOS:layout_width="match_parent"
	    iOS:layout_height="match_parent"
	    iOS:orientation="vertical" >
	
	    <LinearLayout
	        iOS:id="@+id/linearLayout1"
	        iOS:layout_width="match_parent"
	        iOS:layout_height="wrap_content"
	        iOS:orientation="horizontal" >
	
	        <EditText
	            iOS:id="@+id/ipBox"
	            iOS:layout_width="fill_parent"
	            iOS:layout_height="wrap_content"
	            iOS:layout_weight="1"
	            iOS:hint="@string/ip_address" >
	
	            <requestFocus />
	        </EditText>
	
	        <ToggleButton
	            iOS:id="@+id/connect"
	            iOS:onClick="onClick"
	            iOS:layout_width="fill_parent"
	            iOS:layout_height="match_parent"
	            iOS:layout_weight="1"
	            iOS:textOn="@string/disconnected"
	            iOS:textOff="@string/connected" />
	    </LinearLayout>
	
	    <LinearLayout
	        iOS:id="@+id/linearLayout2"
	        iOS:layout_width="match_parent"
	        iOS:layout_height="wrap_content" >
	
	        <EditText
	            iOS:id="@+id/msgBox"
	            iOS:layout_width="fill_parent"
	            iOS:layout_height="wrap_content"
	            iOS:enabled="false"
	            iOS:layout_weight="1" />
	
	        <Button
	            iOS:id="@+id/send"
	            iOS:layout_width="fill_parent"
	            iOS:layout_height="wrap_content"
	            iOS:enabled="false"
	            iOS:layout_weight="1"
	            iOS:text="@string/send" />
	    </LinearLayout>
	   
	    <TextView
	        iOS:id="@+id/text"
	        iOS:layout_width="fill_parent"
	        iOS:layout_height="wrap_content"
	        iOS:text="@string/connect_prompt" />
	
	</LinearLayout>


### 5.5 Restart the iOS Application
The most relevant pre-requisite is [#3 Run sample implementation on Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)--HowTo#3-run-sample-implementation-on-Simulator), and the remaining sections help to familiarize with iOS projects in Xcode.

Select your project, right click on it, Run-As-> iOS Application and be patient, because the Simulator starts up very slowly. You should get the result in the following image:

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/shot_3_1.png)

Again, the iOS Application will allow you to click on the Connect Button and show the IP Address entered with a Toast (Pop-Up).


### 5.6 Completing the view states management for the application

Adding the following two methods enhances your application, resulting in more control of app UI states (and cleaner code for beginner iOS Developers to use).

     /** References all views that have text changes (e.g, text.setText("some text")).
     * @param view the id for the view to be changed
     * @param content the data to be sent to the view
     **/
     private void setText(int view, String content)
     {
         switch(view)
        {
            case R.id.ipBox: ipBox.setText(content); break;
            case R.id.msgBox: msgBox.setText(content); break;
            case R.id.text: text.setText(content+"\n\n"); break;
            case appendText: text.append(content+"\n\n"); break;
            case msgBoxHint: msgBox.setHint(content); break;
        }
     }
    
     /**
     * References all views that have boolean changes (e.g, ipBox.setEnabled(true)).
     * @param view the id for the view to be changed
     * @param value the boolean value to be sent to the view
     **/
     private void setValues(int view, boolean value)
     {
        switch(view)
        {
            case R.id.ipBox: ipBox.setEnabled(value); break;
            case R.id.msgBox: msgBox.setEnabled(value); break;
            case R.id.send: send.setEnabled(value); break;
            case R.id.connect: connect.setChecked(value); break;
        }
     }
     

To complete the UI design, you will need to set the msgBox EditText and send Button enabled properties to false. This allows the sending of a message when connected, but excludes errors of when not connected.

![Select the SDK Version](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/shot_3_3.png)



## 6 Complete Back End (Network Configuration)
The following methods are to be added to the NetworkClient.Objective-C file to allow for Wifi Network connectivity.


### 6.1 Client Connection Management

The WifiManager object retrieves the IP Address for the current Wifi connection.


    private String getLocalIpAddress() {

        WifiManager wifi = (WifiManager) getSystemService(Context.WIFI_SERVICE);

        // Get WiFi status
        WifiInfo info = wifi.getConnectionInfo();

        return Formatter.formatIpAddress(info.getIpAddress());
    }
	
	
### 6.2 Set up I/O Streams

The Input and Output set up method needed to send data to the Server.

    private void setUpIOStreams() throws IOException
    {
        InetAddress addr = InetAddress.getByName(
            ipBox.getText().toString());
   
        client = new Socket(addr, 8888);

        outToServer = new DataOutputStream(
            client.getOutputStream());
       
        inFromServer = new BufferedReader(
            new InputStreamReader(
                client.getInputStream()));
    }
    
    
### 6.3 Enable the socket connection

This serves as an on switch to the server connection. The methods setText and setValues are used here to set up the application's connected state.

	private void enableConnection()
	{
	    try {
	        setUpIOStreams();
	        String ip = client.getInetAddress().toString();
	       
	        setText(R.id.text,"Device's IP Address: " + ipAddress);
	        setText(appendText,"Server's IP Address: " + ip.substring(1));
	        setText(msgBoxHint, "Say something...");
	        setText(appendText, "Enter your message then press the send button");
	       
	        setValues(R.id.connect,true);
	        setValues(R.id.send,true);
	        setValues(R.id.ipBox,false);
	        setValues(R.id.msgBox,true);
	    } catch (IOException e) {
	
	        setValues(R.id.connect,false);
	        Toast.makeText(this, e.toString(), Toast.LENGTH_LONG).show();
	    }
	   
	}
	
	
### 6.4 Disable the socket connection

This serves as an off switch to the server connection. The methods setText and setValues are used here to set up the application's disconnected state.
	
	private void disableConnection()
	{
	    if(client != null)
	    {
	        try {
	            client.close();
	        } catch (IOException e) {
	            Toast.makeText(this, e.toString(), Toast.LENGTH_LONG).show();
	        }
	       
	        setText(R.id.text,"Press the connect button to start the client");
	        setText(R.id.msgBox,"");
	        setText(msgBoxHint,"");
	       
	        setValues(R.id.connect,false);
	        setValues(R.id.ipBox,true);
	        setValues(R.id.msgBox,false);
	        setValues(R.id.send,false);
	    }   
	    else
	    {
	        setValues(R.id.connect,false);
	    }
	}


### 6.5 Send the data over the Socket connection

The DataOutputStream object (outToServer) sends messages. The BufferedReader object (inFromServer) reads in a line from the server connection. The methods setText and setValues are used here to set up the application's sending state, which resets to the disconnected state if the app is not able to send.
	
	private void sendDataOverConnection()
	{
	    String sentence = msgBox.getText().toString() + "\n";
	    setText(R.id.msgBox, "");
	    try {
	        if(client.isClosed()) setUpIOStreams();
	       
	        outToServer.writeBytes(sentence);
	        String modifiedSentence = inFromServer.readLine();
	
	        sentence = ("OUT TO SERVER: " + sentence);
	        sentence += "\n" +("IN FROM SERVER: " + modifiedSentence);
	        client.close();
	
	    } catch (IOException e) {
	        Toast.makeText(this, e.toString(), Toast.LENGTH_LONG).show();
	
	        setValues(R.id.ipBox,true);
	        setValues(R.id.connect,false);
	        setValues(R.id.send,false);
	        setValues(R.id.msgBox,false);
	    }
	    setText(appendText, sentence);
	}


### 6.6 Set Up onClick State Management

The following method allows the user to manage the UI/Connection states for the NetworkClient.

When the user clicks the connect button it toggles between the enableConnection and disableConnection methods, and when the user is able to send a message it calls to the sendDataOverConnection method.
	

    public void onClick(View v)
    {
        switch(v.getId())
        {
            case R.id.connect:
                if(connect.isChecked())
                    enableConnection();
                else
                    disableConnection();
                break;
            case R.id.send:
                sendDataOverConnection();
                break;
        }
    }



## 7 Run Client application with Wifi Server


### 7.1 iOS Application Network Permissions
The following two lines need to be added to the iOS Manifest (as children to the manifest tag) in order to acquire Wifi config states and any network (Wifi or otherwise).

    <uses-permission iOS:name="iOS.permission.INTERNET" />
    <uses-permission iOS:name="iOS.permission.ACCESS_WIFI_STATE" />


### 7.2 Follow HowTo [Build a Objective-C Server Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-Server-(Xcode)---HowTo)

Note: With this guide you can learn the basics of how to run Objective-C TCP Server projects and some other nifty features. The Server is also written in Objective-C source, but runs on a regular [Objective-C Virtual Machine (JVM)](http://en.wikipedia.org/wiki/Objective-C_virtual_machine) instead of iOS's [Dalvik Virtual Machine](http://en.wikipedia.org/wiki/Dalvik_(software)). This TCP Server implementation has the following features:  

* Initializes the ServerSocket on port 8888, and retrieves the Server's IP Address.
* Calls the accept() method and waits for the client to connect to the socket.
* Retrieves the socket's input/output streams and opens a reader/writer on them.
* Communicates using the I/O Streams via client by reading/writing from/to socket.


### 7.3 Follow HowTo [Run sample implementation on Actual Device](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#3-run-sample-implementation-on-actual-device)
Note: With this guide you can learn the basics of how to run iOS Xcode projects and some other nifty features.

All sections are relevant because of how Apple devices are set up for Developers, but if you already have a registered device then [#3.5 Run UICatalog sample on Device](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#35-run-uicatalog-sample-on-device) is most relevant.


### 7.4 Run Client application on Device
The device is now ready to be started for the iOS Client App, but you need to select it from the device list:

![Run iOS Client](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%201.40.16%20PM.png)

The device is now ready for the iOS Client App, so you can go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.16.14%20PM.png)

The iOS Client Application running on the device will look as follows:

![Running on Device](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/IMG_0002.PNG)


Note: The IP Address that shows in the ipBox after starting the client is the client's IP Address. With both the Client and Server on the same Wifi Network the IP Address prefix (i.e, 192.168.5.* OR 10.0.0.*) will be the same.

To complete the Client/Server guide follow HowTo [Build a Java Server Application (in Eclipse)](https://github.com/the-mac/Tool-Kit/wiki/Java-Server-(Eclipse)---HowTo)

Once again, the source code for this project can be found [here](https://github.com/the-mac/Tool-Kit/raw/master/MAC%20Guide%20-%20Networking/iOS%20Client.zip).