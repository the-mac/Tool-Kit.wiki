## This MAC Guide describes how to run an Android Network application using the Eclipse IDE.
The version of android used in this guide is 2.3.3 (Gingerbread to simplify Network calls), and is displayed (in screenshots) using Eclipse (Indigo) and an older version of the Android Plugin. The Server that the Android Client application will connect to will be written in plain Java.

Prerequisites for this guide are HowTo:
* [Build a Java Application (in Eclipse)](https://github.com/the-mac/Tool-Kit/wiki/Java-(Eclipse)---How-To)
* [Build an Android Application (in Eclipse)](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo)

In this guide, you will be covering the following topics:
* [Set Up Android Project](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo#1-set-up-eclipse-environment-for-android)
* [Run the template project on an emulator](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo#2-import-api-demos-sample-project-from-android-sdk)
* [Set up the Front End (User Interface for Button Clicks and Text Input)](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo#3-run-sample-implementation-on-emulator)
* [Run the Front End project on an emulator](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo#2-import-api-demos-sample-project-from-android-sdk)
* [Set up the Back End (Network Calls and Application State)](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo#3-run-sample-implementation-on-emulator)
* [Run the project's Front/Back End on an actual Android device](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo#4-run-sample-implementation-on-actual-device)
* [Set up the Client application for connecting to a Java Server](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo#4-run-sample-implementation-on-actual-device)

The guide concludes with an Android Client that connects to the Java Server's TCP connection (ServerSocket).

## 1 Set Up Android Project

### 1.1 Create an Android Project
Select File → New → Other → Android → Android Project and create the Android project "AClient", by entering the name in the box labeled Project Name: 

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.53.25%20AM.png)

Then select the SDK Version of choice that you have available.

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.53.25%20AM.png)

Click Next to move on to the Application Info dialog, and make needed changes.

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.53.25%20AM.png)

Press "Finish", and this then creates the following directory structure.

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.53.25%20AM.png)

Note: While "res" contains structured values which are known to the Android platform the directory "assets" can be used to store any kind of data. In Java you can access this data via the AssetsManager and the method getAssets().

## 2 Run the template project on an emulator
### 2.1 Follow HowTo [Build an Android Application (in Eclipse)](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo)
Note: With this guide you can learn the basics of how to work with Android Eclipse projects and some of its nifty features. 

The most relevant section is [#3 Run sample implementation on Emulator](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo#3-run-sample-implementation-on-emulator), and the remaining sections help to familiarize with android projects in eclipse.

Once you have a working emulator, to start the Android Application, select your project, right click on it, Run-As-> Android Application and be patient, because the emulator starts up very slowly. You should get the following result.

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.53.25%20AM.png)

## 3 Set up the Front End (User Interface for Button Clicks and Text Input)

### 3.1 Open XML Layout File
The Android SDK allows to define certain artifacts, e.g. strings and UI's, in two ways, via a rich editor and directly via XML. The following description tries to use the rich UI but for validation lists also the XML. You can switch between both things by clicking on the tab on the lower part of the screen. For example in the Package Explorer select "res/layout/main.xml".

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.53.25%20AM.png)

Now select the Palette “Layouts” section and drag 2 “Linear Layout (Horizontal)” objects onto the existing Linear Layout (above the TextView). Verify there are two LinearLayout views are there by selecting the main.xml tab at the bottom. The file will look as follows:

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.53.25%20AM.png)


### 3.2 Open XML Values File
Android allows you to create attributes for all types of resources, (e.g. for strings and / or colors). These attributes can be used in your UI definition via XML or in your Java source code.

Select the file "res/values/strings.xml" and once opened you can press "Add" under the Design tab.

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.53.25%20AM.png)

Select "String" and enter "connect_prompt" as the name and "Start the client pressing the connect button" as the value.

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.53.25%20AM.png)

Now you can add the following "String" attributes to the string resources.

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.53.25%20AM.png)

Right-click on the text object “Hello World, AClientActivity!” in the Graphical Layout. Select Edit on the context menu to change the text to the connect_prompt string resource.

Note: String attributes can translate the application, by changing the region of the phone.

Table 1. String Attributes

Name	Value
send_prompt	Enter your message then press the send button
ip_address	IP Address
message_prompt	Say something...
device_ip	Device\'s IP Address:
server_ip	Server\'s IP Address:
connnected	Connected
disconnnected	Disconnected
send	Send

Switch to the XML representation and validate the values.

	<?xml version="1.0" encoding="utf-8"?>
	<resources>
	
	    <string name="hello">Hello World, AClientActivity!</string>
	    <string name="app_name">AClient</string>
	    <string name="connect_prompt">Start the client by pressing the connect button</string>
	    <string name="send_prompt">Enter your message and press the send button</string>
	    <string name="ip_address">IP Address</string>
	    <string name="message_prompt">Say something...</string>
	    <string name="device_ip">Device\'s IP Address: </string>
	    <string name="server_ip">Server\'s IP Address: </string>
	    <string name="connected">Connect</string>
	    <string name="disconnected">Disconnect</string>
	    <string name="send">Send</string>
	
	</resources>
	
### 3.3 Add UI Elements
Select "res/layout/main.xml" and open the Android editor via a double-click. This editor allows you to create the UI via drag and drop or via the XML source code. You can switch between both representations via the tabs at the bottom of the editor. For changing the position and grouping elements you can use the outline view.

The following shows a screenshot of the Palette view from which you can drag and drop new UI elements into your layout. Please note that the "Palette" view changes frequently so your view might be a bit different.

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.53.25%20AM.png)

From the “Palette” view, select Text Fields and locate “Plain Text”. Drag this onto the first Linear Layout (orange section) to create a text input field. Next, from the “Palette” view, select Form Widgets and locate “Toggle Button”. Drag this onto the same Linear Layout (first orange section) to create a toggle button. Then, Right click on the Toggle button and select LayoutHeight and choose the Match Parent option.

Now click on the “Palette” view, select Text Fields and locate “Plain Text”. Drag this onto the second Linear Layout (orange section) to create a text input field. Next, from the “Palette” view, select Form Widgets and locate “Button”. Drag this onto the same Linear Layout (second orange section) to create a button.

The result should look like the following:

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.53.25%20AM.png)

Switch to the "main.xml" view and verify that your XML looks like the following.
	
	<?xml version="1.0" encoding="utf-8"?>
	<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
	    android:layout_width="match_parent"
	    android:layout_height="match_parent"
	    android:orientation="vertical" >
	
	    <LinearLayout
	        android:id="@+id/linearLayout1"
	        android:layout_width="match_parent"
	        android:layout_height="wrap_content"
	        android:orientation="horizontal" >
	
	        <EditText
	            android:layout_width="fill_parent"
	            android:layout_height="wrap_content"
	            android:layout_weight="1" >
	
	            <requestFocus />
	        </EditText>
	
	        <ToggleButton
	            android:layout_width="fill_parent"
	            android:layout_height="match_parent"
	            android:layout_weight="1" />
	    </LinearLayout>
	
	    <LinearLayout
	        android:id="@+id/linearLayout2"
	        android:layout_width="match_parent"
	        android:layout_height="wrap_content" >
	
	        <EditText
	            android:layout_width="fill_parent"
	            android:layout_height="wrap_content"
	            android:layout_weight="1" />
	
	        <Button
	            android:layout_width="fill_parent"
	            android:layout_height="wrap_content"
	            android:layout_weight="1" />
	    </LinearLayout>
	    
	    <TextView
	        android:layout_width="fill_parent"
	        android:layout_height="wrap_content"
	        android:text="@string/hello" />
	
	</LinearLayout>
	

### 3.4 Edit UI properties
If you select a UI element you can change its properties via the properties view. Most of the properties can be changed via the right mouse menu. You can also edit properties of fields directly in XML. Typically you change properties directly in the XML file as this is much faster. But the right mouse functionality is nice if you are searching for a certain property.

We will change the intial text for the ToggleButton to the connected string.xml connected resource. Right click on the ToggleButton view and select the Edit Text option, then set textOff as the connected string resource. Then set textOn as the disconnected string resource. We have now set the ToggleButton responses to connected and disconnected when clicking that button.

Now use the right mouse click on the first EditText object to assign the "ip_address" string attribute to its "Edit Hint" property. After clicking the view you will be presented with the string resource options, select the ip_address resources through the context menu.

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.53.25%20AM.png)

Now set the "send" string attribute to the second Button view.

From now on I assume you are able to use the properties menu on the UI elements. You can either edit the XML file or modify the properties via right mouse click.


	<?xml version="1.0" encoding="utf-8"?>
	<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
	    android:layout_width="match_parent"
	    android:layout_height="match_parent"
	    android:orientation="vertical" >
	
	    <LinearLayout
	        android:id="@+id/linearLayout1"
	        android:layout_width="match_parent"
	        android:layout_height="wrap_content"
	        android:orientation="horizontal" >
	
	        <EditText
	            android:id="@+id/ipBox"
	            android:layout_width="fill_parent"
	            android:layout_height="wrap_content"
	            android:layout_weight="1"
	            android:hint="@string/ip_address" >
	
	            <requestFocus />
	        </EditText>
	
	        <ToggleButton
	            android:id="@+id/connect"
	            android:onClick="onClick"
	            android:layout_width="fill_parent"
	            android:layout_height="match_parent"
	            android:layout_weight="1"
	            android:textOn="@string/disconnected"
	            android:textOff="@string/connected" />
	    </LinearLayout>
	
	    <LinearLayout
	        android:id="@+id/linearLayout2"
	        android:layout_width="match_parent"
	        android:layout_height="wrap_content" >
	
	        <EditText
	            android:id="@+id/msgBox"
	            android:layout_width="fill_parent"
	            android:layout_height="wrap_content"
	            android:enabled="false"
	            android:layout_weight="1" />
	
	        <Button
	            android:id="@+id/send"
	            android:layout_width="fill_parent"
	            android:layout_height="wrap_content"
	            android:enabled="false"
	            android:layout_weight="1"
	            android:text="@string/send" />
	    </LinearLayout>
	   
	    <TextView
	        android:id="@+id/text"
	        android:layout_width="fill_parent"
	        android:layout_height="wrap_content"
	        android:text="@string/connect_prompt" />
	
	</LinearLayout>
	
## 4 Run the Front End project on an emulator
### 4.1 Restart the Android Application
The most relevant prerequisite is [#3 Run sample implementation on Emulator](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo#3-run-sample-implementation-on-emulator), and the remaining sections help to familiarize with android projects in eclipse.

Select your project, right click on it, Run-As-> Android Application and be patient, because the emulator starts up very slowly. You should get the following result:

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.53.25%20AM.png)

## 5 Complete Front End (Application State Set Up)

### 5.1 Set up all views for the application

The image below links to a video that provides an example of how to import an Android SDK sample. 
(CTRL + Click to open video in a new window or tab).

[![Download/Import API Demos Sample](http://share.gifyoutube.com/Ke0qrp.gif)](http://www.youtube.com/embed/YeG9A0RBy2I?feature=player_embedded)

The steps from the video can be followed in section 2.1+

### 5.2 Add Button listener to application (through source code)

The highlighted portions below allow button interaction.

	
	package android.client;
	
	import android.app.Activity;
	import android.os.Bundle;
	import android.view.View;
	import android.view.View.OnClickListener;
	import android.widget.Button;
	import android.widget.EditText;
	import android.widget.TextView;
	import android.widget.Toast;
	import android.widget.ToggleButton;
	
	public class AClientActivity extends Activity implements OnClickListener {
	   
	    // Used to reference UI elements of main.xml
	    private TextView text;
	    private EditText msgBox;
	    private EditText ipBox;
	    private ToggleButton connect;
	    private Button send;
	   
	    /** Create all UI Elements and reference them locally.*/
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


### 5.3 Restart the Android Application
The most relevant prerequisite is [#3 Run sample implementation on Emulator](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo#3-run-sample-implementation-on-emulator), and the remaining sections help to familiarize with android projects in eclipse.

Select your project, right click on it, Run-As-> Android Application and be patient, because the emulator starts up very slowly. With the new changes you can you can now input an IP Address. The Android Application will now allow you to click on the Connect Button and show the IP Address entered with a Toast (Pop-Up). You should get the result in following image:

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-05-28%20at%204.53.25%20AM.png)

### 5.4 Add Button listener to application (through xml code)

Here is where you can do the same as Section 3.2, but with one line of code in the main.xml file.
	
	package android.client;
	
	import android.app.Activity;
	import android.os.Bundle;
	import android.view.View;
	import android.widget.Button;
	import android.widget.EditText;
	import android.widget.TextView;
	import android.widget.Toast;
	import android.widget.ToggleButton;
	
	public class AClientActivity extends Activity{
	   
	    // Used to reference UI elements of main.xml
	    private TextView text;
	    private EditText msgBox;
	    private EditText ipBox;
	    private ToggleButton connect;
	    private Button send;
	   
	    /** Create all UI Elements and reference them locally.*/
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

In the case of the onClick method in AClientActivity, using the main.xml file to reference it you minimize the code from three lines in AClientActivity to one line in main.xml.

Here is main.xml file with the addition of the onClick property on the "connect" ToggleButton:
	
	<?xml version="1.0" encoding="utf-8"?>
	<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
	    android:layout_width="match_parent"
	    android:layout_height="match_parent"
	    android:orientation="vertical" >
	
	    <LinearLayout
	        android:id="@+id/linearLayout1"
	        android:layout_width="match_parent"
	        android:layout_height="wrap_content"
	        android:orientation="horizontal" >
	
	        <EditText
	            android:id="@+id/ipBox"
	            android:layout_width="fill_parent"
	            android:layout_height="wrap_content"
	            android:layout_weight="1"
	            android:hint="@string/ip_address" >
	
	            <requestFocus />
	        </EditText>
	
	        <ToggleButton
	            android:id="@+id/connect"
	            android:onClick="onClick"
	            android:layout_width="fill_parent"
	            android:layout_height="match_parent"
	            android:layout_weight="1"
	            android:textOn="@string/disconnected"
	            android:textOff="@string/connected" />
	    </LinearLayout>
	
	    <LinearLayout
	        android:id="@+id/linearLayout2"
	        android:layout_width="match_parent"
	        android:layout_height="wrap_content" >
	
	        <EditText
	            android:id="@+id/msgBox"
	            android:layout_width="fill_parent"
	            android:layout_height="wrap_content"
	            android:enabled="false"
	            android:layout_weight="1" />
	
	        <Button
	            android:id="@+id/send"
	            android:layout_width="fill_parent"
	            android:layout_height="wrap_content"
	            android:enabled="false"
	            android:layout_weight="1"
	            android:text="@string/send" />
	    </LinearLayout>
	   
	    <TextView
	        android:id="@+id/text"
	        android:layout_width="fill_parent"
	        android:layout_height="wrap_content"
	        android:text="@string/connect_prompt" />
	
	</LinearLayout>

### 5.5 Completing the view management for the application

Adding the following two methods enhances your application, resulting in organized interaction of the views.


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
     

Upon completion of the UI design, set the msgBox EditText and send Button enabled properties to false. This eliminates the possibilities of errors when not connected.

![Select the SDK Version](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/SelectBuildTarget.png)

## 6 Complete Back End (Network Calls)

### 6.1 Client Connection Management

The WifiManager object retrieves the IP Address for the current Wifi connection.


	private String getLocalIpAddress() {

        WifiManager wifi = (WifiManager) getSystemService(Context.WIFI_SERVICE);

        // Get WiFi status
        WifiInfo info = wifi.getConnectionInfo();

        return Formatter.formatIpAddress(info.getIpAddress());
    }
	
### 6.2 Set up I/O Streams

The Input and Output streams area needed to send the data to the Server.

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

This serves as an on switch to the server connection. Methods setText and setValues used here create the initial state of the application.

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

This serves as an off switch to the server connection.
	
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

The DataOutputStream object (outToServer) sends messages. The BufferedReader object (inFromServer) reads in a line from the server connection.
	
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

To access Developer settings, open the Developer options in the system Settings. On Android 4.2 and higher, the Developer options screen is hidden by default. 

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