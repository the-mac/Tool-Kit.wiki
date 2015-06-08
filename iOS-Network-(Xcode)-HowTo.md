## This MAC Guide describes how to run an iOS Network application using the Xcode IDE.
The version of iOS used in this guide is 2.3.3 - Level 10 (Gingerbread to simplify Network calls). The Server that the iOS Client application will connect to will be written in plain Objective-C.

Prerequisites for this guide are HowTo:
* [Build a Objective-C Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)-HowTo)
* [Build an iOS Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo)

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

Press "Create", and this then creates the following directory structure.

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-02%20at%2011.12.06%20PM.png)



### 1.2 Set Up NetworkClient file

Create class by the name "NetworkClient", and it will generate the NetworkClient.h and NetworkClient.m files.

![Create NetworkClient](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/CreateiOSXMLFile.png)

### 1.3 Follow HowTo [Design an Interface Builder UI (in Xcode)](#)
Note: With this guide you can learn the basics of how to work with Xcode Interface Builder and some of its nifty features.

The most relevant section is [#1 Inserting objects, and Setting Constraints](#), and the remaining sections help to familiarize with Xcode.


### 1.4 Set up the NetworkClient.xib file (inside the Interface Builder)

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


## 2 Run the template project on an Simulator


### 2.1 Follow HowTo [Build an iOS Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)--HowTo)

Note: With this guide you can learn the basics of how to work with iOS Xcode projects and some of Xcode's nifty features. 

The most relevant section is [#3 Run sample implementation on Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)--HowTo#3-run-sample-implementation-on-Simulator), and the remaining sections help to familiarize with iOS projects in Xcode.

Once you have a working Simulator, you can start the iOS Application. First select your project, or right click on it, then select Run-As-> iOS Application and be patient, because the Simulator starts up very slowly. You should get a blank screen, but the application will run.



## 3 Set up the Front End (UI Configuration)


### 3.1 Open XML Values File
iOS allows you to create attributes for all types of resources such as strings, colors and more. These attributes can be used throughout your UI definitions via XML or in Objective-C source code.

Select the file "res/values/strings.xml" and once you have opened strings.xml you can press "Add" (which is on the Design tab that opens by default).

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/shot_2_3.png)

Select "String" from the Resource options.

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/shot_1_6.png)

Then enter "connect_prompt" as the name and "Start the client by pressing the connect button" as the value (for your new string).

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/shot_1_7.png)

Now you can add the following "String" attributes to your string resources.

#### Table 1. String Attributes
Name  | Value
------------- | -------------
send_prompt	 | Enter your message then press the send button
ip_address	 | IP Address
message_prompt	 | Say something...
device_ip	 | Device\'s IP Address:
server_ip	 | Server\'s IP Address:
connnect	 | Connect
disconnnect	 | Disconnect
send	 | Send

Note: String attributes can be translated and placed in the application, and by simply changing the region of the phone the language changes to to your prepared translations.

Switch to the XML representation and validate the values.

	<?xml version="1.0" encoding="utf-8"?>
	<resources>
	
	    <string name="hello">Hello World, NetworkClient!</string>
	    <string name="app_name">NetworkClient</string>
	    <string name="connect_prompt">Start the client by pressing the connect button</string>
	    <string name="send_prompt">Enter your message and press the send button</string>
	    <string name="ip_address">IP Address</string>
	    <string name="message_prompt">Say something...</string>
	    <string name="device_ip">Device\'s IP Address: </string>
	    <string name="server_ip">Server\'s IP Address: </string>
	    <string name="connect">Connect</string>
	    <string name="disconnect">Disconnect</string>
	    <string name="send">Send</string>
	
	</resources>
	
	
### 3.2 Open XML Layout File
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


### 7.3 Follow HowTo [Run sample implementation on Actual Device](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)--HowTo#4-run-sample-implementation-on-actual-device)
Note: With this guide you can learn the basics of how to run iOS Xcode projects and some other nifty features.

The most relevant section is [#4.2 Run API Demos sample on Device](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)--HowTo#42-run-api-demos-sample-on-device), and the remaining sections help to familiarize with iOS and Xcode.


### 7.4 Run Client application on Device

The Client App is ready for a device, so we can go to the "Run" Menu (or right click in Package Explorer) to run the application.

![Run Client App](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%207.49.13%20PM.png)

Now Right Click project for "Context Menu" -> "Run As" -> "iOS Application"

The Client Application running on the device will look as follows:

![Run Client application on Device](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screenshot_2015-06-03-05-26-41.png)

Note: The IP Address that shows in the ipBox after starting the client is the client's IP Address. With both the Client and Server on the same Wifi Network the IP Address prefix (i.e, 192.168.5.* OR 10.0.0.*) will be the same.

To complete the Client/Server guide follow HowTo [Build a Java Server Application (in Eclipse)](https://github.com/the-mac/Tool-Kit/wiki/Java-Server-(Eclipse)---HowTo)

Once again, the source code for this project can be found [here](https://github.com/the-mac/Tool-Kit/raw/master/MAC%20Guide%20-%20Networking/iOS%20Client.zip).