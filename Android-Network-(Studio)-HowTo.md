## This MAC Guide describes how to run a basic Android Network application using the Studio IDE.
This guide teaches progressively about the different components of an Android project, and the different components of an Android User Experience (UX). The version of android used in this guide is 2.3.3 - Level 10 (Gingerbread to simplify Network calls). The Server that the Android Client application will connect to will be written in plain Java.

Prerequisites for this guide are HowTo:
* [Build a Java Application (in Eclipse)](https://github.com/the-mac/Tool-Kit/wiki/Java-(Eclipse)---HowTo)
* [Build an Android Application (in Studio)](https://github.com/the-mac/Tool-Kit/wiki/Android-(Studio)-HowTo)

In this guide, you will be covering the following topics:
* [Set Up Android Project](https://github.com/the-mac/Tool-Kit/wiki/Android-Network-(Studio)-HowTo#1-set-up-android-project)
* [Run the template project on an emulator](https://github.com/the-mac/Tool-Kit/wiki/Android-Network-(Studio)-HowTo#2-run-the-template-project-on-an-emulator)
* [Set up the Front End (UI Configuration)](https://github.com/the-mac/Tool-Kit/wiki/Android-Network-(Studio)-HowTo#3-set-up-the-front-end-ui-configuration)
* [Run the Front End project on an emulator](https://github.com/the-mac/Tool-Kit/wiki/Android-Network-(Studio)-HowTo#4-run-the-front-end-project-on-an-emulator)
* [Complete Front End (Control View States)](https://github.com/the-mac/Tool-Kit/wiki/Android-Network-(Studio)-HowTo#5-complete-front-end-control-view-states)
* [Complete Back End (Network Configuration)](https://github.com/the-mac/Tool-Kit/wiki/Android-Network-(Studio)-HowTo#6-complete-back-end-network-configuration)
* [Run Client application with Wifi Server](https://github.com/the-mac/Tool-Kit/wiki/Android-Network-(Studio)-HowTo#7-run-client-application-with-wifi-server)

The source code for this project can be found [here](https://github.com/the-mac/Tool-Kit/raw/master/MAC%20Guide%20-%20Networking/AndroidClient.zip).

The guide concludes with an Android Client that connects to a Java Server's TCP connection (ServerSocket).

## 1 Set Up Android Project

### 1.0 Execute the Studio Application

Once you can execute the Studio file, it will present a few options for you to select.

![Execute Studio](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-16%20at%203.59.52%20AM.png)

### 1.1 Start a new Android Studio Project

Select "Start a new Android Studio Project", and fill in details for the project:

![Android Studio Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-24%20at%206.53.15%20AM.png)

Once the details are filled in, you can then click "Next".

### 1.2 Target Android Devices
By default the "Phone and Tablet" will be selected, then select API 14: Android 4.0 (for now).

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-24%20at%2010.54.13%20PM.png)

Click Next to move on to the "Add Activity to Mobile", and select "Add No Activity".

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-24%20at%2011.21.22%20PM.png)

Note: Selecting Add no activity allows for a detailed Guide, and will provide an opportunity to create view components from scratch.

Press "Finish", and this then creates your project.

### 1.4 Display Project Structure

To view the entire project structure, select "Project" at the top left of the IDE:

![Select Project Structure](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-24%20at%2011.05.35%20PM.png)

This displays the following directory structure for your project.

![Project Directory Structure](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-24%20at%2011.10.35%20PM.png)

### 1.5 Set Up Android Client Starter Project

Note: Android automatically sets up the project for you with image resources, string resources and references to those resources; but we will need to remove/update those files to make the guide easier to follow (for beginners).

First, start by removing the contents of the "src/main/res" directory

![Project Directory Resources](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-25%20at%2012.17.11%20AM.png)

Next open the "AndroidManifest.xml" file and replace the contents with the following:
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="us.the.mac.networking">
    <application
        android:allowBackup="true" >

    </application>
</manifest>
```

Next open the "app/build.gradle" file and replace the contents with the following:
```groovy
apply plugin: 'com.android.application'

android {

    compileSdkVersion 10

    defaultConfig {

        applicationId "us.the.mac.networking"
        minSdkVersion 10
        targetSdkVersion 10

        versionCode 1
        versionName "1.0"
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"

    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}
```

Next, copy the contents below:

```java
import android.app.Activity;
import android.os.Bundle;

public class NetworkClient extends Activity {

    /** Called when the activity is first created. */
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.main);
    }
}

```

Lastly, create class by the name "NetworkClient" by pasting the contents above into the java directory (or package) "us/the/mac/networking":

![Paste Network Client](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-25%20at%2012.53.28%20AM.png)

Note: There will be an error with the line containing "setContentView(R.layout.main);", but this error will be fixed after the next step by letting the IDE automatically generate the R.layout.main reference.

### 1.6 Create the main.xml file (inside the res/layout folder)

Note: We deleted the layout folder in section [1.5](https://github.com/the-mac/Tool-Kit/wiki/Android-Network-(Studio)-HowTo#15-set-up-android-client-starter-project), but we need to create a new one now.

Start by right clicking on the res directory and selecting the "New" > "Directory" options:

![New Layout Directory](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-25%20at%201.04.43%20AM.png)

Next, right click on the res/layout directory and select the "New" > "Layout resource file" options:

![New Layout Resource](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-25%20at%201.06.16%20AM.png)

Keep LinearLayout as the type of layout file to create, and name the file main.

![Select Linear Layout](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-25%20at%201.06.42%20AM.png)

Click "OK" and this file will now be created in the "res/layout" folder of the Android project's app module.

Note: While "res" contains structured values which are known to the Android platform (can be referenced using the generated R.layout.*) the directory "assets" can be used to store any kind of data. In Java you can access the assets folder data via the AssetsManager using the method getAssets().

## 2 Run the template project on an emulator

### 2.0 Insert Activity Reference

To run the "NetworkClient", you need to have a global reference to it in your Android Manifest file. Let do that by using the suggested option (from ALT + Enter in Studio):

![Insert Activity Reference](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-08-01%20at%207.27.43%20PM.png)

Once you complete the insertion, your manifest file should look as follows:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="us.the.mac.networking">
    <application
        android:allowBackup="true" >
        <activity android:name=".NetworkClient" >
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

### 2.1 Follow HowTo [Build an Android Application (in Studio)](https://github.com/the-mac/Tool-Kit/wiki/Android-(Studio)-HowTo)

Note: With this guide you can learn the basics of how to work with Android projects and some of Studio's nifty features.

The most relevant section is [#3 Run sample implementation on Emulator](https://github.com/the-mac/Tool-Kit/wiki/Android-(Studio)-HowTo#3-run-sample-implementation-on-emulator), and the remaining sections help to familiarize with Android projects in Studio.

Once you have a working emulator, you can start the Android Application. You can do this by selecting the play button on the top right of the IDE.

![Run the Emulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-16%20at%201.18.56%20PM.png)


## 3 Set up the Front End (UI Configuration)

### 3.1 Open XML Values File
Android allows you to create attributes for all types of resources such as strings, colors and more. These attributes can be used throughout your UI definitions via XML or in Java source code.


Note: We deleted the values folder in section [1.5](https://github.com/the-mac/Tool-Kit/wiki/Android-Network-(Studio)-HowTo#15-set-up-android-client-starter-project), but we need to create a new one now.

Start by right clicking on the res directory and selecting the "New" > "Directory" options:

![New Values Resource](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-25%20at%2011.00.03%20PM.png)

Next, right click on the res/values directory and select the "New" > "Values resource file" options:

![New Values Directory](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-25%20at%2010.50.57%20PM.png)

Name the file "strings", and then click "OK" and this file will now be created in the "res/values" folder of the Android project's app module.

![Name File Strings](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-25%20at%2010.55.46%20PM.png)

The file "res/values/strings.xml" will open and can be edited in raw text (as is) or with the "Translations Editor" that allows multiple languages for your app. Within the "Translations Editor" you can click on the "+" sign on the top left, and then fill out the fields.

![Open Translations Editor](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-25%20at%2011.59.55%20PM.png)


Start by entering "connect_prompt" as the name and "Start the client by pressing the connect button" as the value (for your new string resources).

![New String Resource](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-26%20at%2012.38.35%20AM.png)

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
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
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
```
### 3.2 Open XML Layout File

Open "res/layout/main.xml" in the Project Explorer. Once the file is open, you will notice that you can switch between Design and Text representations via the tabs at the bottom of the editor. The Design editor allows you to create the UI via drag and drop, but Text editor allows editing via the XML source code. The following shows a screenshot of the Palette view from which you can drag and drop new UI elements into your Design. Please note that the "Palette" view changes frequently so your view of it might be a bit different. 

![View Pallet](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-30%20at%2011.54.17%20PM.png)

Add the first view (a TextView) to your LinearLayout from the “Palette” view. First, select “Text” and locate “TextView” in the “Palette” view. Drag this object onto the main Linear Layout (orange section) to create our first text field.

![Drag Text View](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-26%20at%201.19.18%20AM.png)

In the Design View for main.xml, click on the TextView object then select Edit on the side menu to change the text property to the "connect_prompt" string resource.

![Select String For Text View](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-26%20at%207.22.08%20AM.png)

![Edit Text View](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-30%20at%204.06.23%20AM.png)

Now select the Palette “Layouts” section and drag 2 “Linear Layout (Horizontal)” objects onto the existing Linear Layout (above the TextView). Verify there are two LinearLayout views are there by selecting the main.xml tab at the bottom. The file will look as follows:

![Palette -> Layouts -> LinearLayout](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-30%20at%204.29.04%20AM.png)

### 3.3 Add Remaining UI Elements
Open "res/layout/main.xml" to the Design editor to view the Pallete. 

![View Pallet](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-30%20at%2011.54.17%20PM.png)

From the “Palette” view, select the "Text" option and locate “Plain Text”. Drag this onto the first Linear Layout (orange section) to create a text input field. Next, from the “Palette” view, select Form Widgets and locate “Toggle Button”. Drag this onto the same Linear Layout (first orange section) to create a toggle button. Then, Right click on the Toggle button and select LayoutHeight and choose the Match Parent option.

Now click on the “Palette” view, select the "Text" option and locate “Plain Text”. Drag this onto the second Linear Layout (orange section) to create a text input field. Next, from the “Palette” view, select Form Widgets and locate “Button”. Drag this onto the same Linear Layout (second orange section) to create a button.

The result should look like the following:

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/shot_2_1_2.png)

Switch to the "Text" tab (on the bottom) and verify that your XML looks like the following.

```xml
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
        android:text="@string/connect_prompt" />

</LinearLayout>
```

### 3.4 Edit UI properties
If you select a UI element you can change its properties via the properties side menu. Even though all of the properties can be viewed/changed via the side menu, the search is also accessible from the top of the side menu.

![Property Search](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-08-01%20at%203.58.44%20AM.png)

Alternatively, you can also edit properties of fields directly in XML. Typically you change properties directly in the XML file as this is much faster; But the search functionality is nice if you are looking for a specific property.

Let's start by clicking on the first EditText object to assign the "ip_address" string attribute to its "hint" property. 

![Select IP Address](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-31%20at%2012.28.23%20AM.png)

After clicking the options button on the right, you will be presented with the string resource options. Next, select the ip_address resource through the dialog and click "OK".

![Update IP Address](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-31%20at%2012.29.49%20AM.png)

We will also need to change the text properties for the ToggleButton to the connect/disconnect string.xml resources. Click on the ToggleButton view and search for the "text" options, then set textOff as the "connect" string resource. Then set textOn as the "disconnect" string resource. We have now set the ToggleButton states to "Connect" and "Disconnect" when clicking the toggle button.

Now set the "send" string attribute to the second Button.

From now on this guide assumes you are able to use the properties side menu on the UI elements, but you can also edit the XML file.

```xml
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
            android:layout_width="fill_parent"
            android:layout_height="match_parent"
            android:layout_weight="1"
            android:textOn="@string/disconnect"
            android:textOff="@string/connect" />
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
```

## 4 Run the Front End project on an emulator

### 4.1 Restart the Android Application
The most relevant section is [#3 Run sample implementation on Emulator](https://github.com/the-mac/Tool-Kit/wiki/Android-(Studio)-HowTo#3-run-sample-implementation-on-emulator), and the remaining sections help to familiarize with Android projects in Studio.

Once you have a working emulator, you can start the Android Application. You can do this by selecting the play button on the top right of the IDE.

![Run the Emulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-16%20at%201.18.56%20PM.png)

## 5 Complete Front End (Control View States)

### 5.1 Set up all views for the application

Using the setUpAllViews method allows for the assignment of all the UI object references in one place. The UI objects can be mapped to the views that were drug onto the main.xml file (e.g., TextView, EditText, ToggleButton and more).

```java
package us.the.mac.networking;

import android.app.Activity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;
import android.widget.ToggleButton;

public class NetworkClient extends Activity {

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
```

### 5.2 Add Button listener to application (through Java code)

The "implements OnClickListener", "connect.setOnClickListener" and "public void onClick" portions below allow for button interaction.

```java
package us.the.mac.networking;

import android.app.Activity;
import android.os.Bundle;
import android.view.View;
import android.view.View.OnClickListener;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;
import android.widget.ToggleButton;

public class NetworkClient extends Activity implements View.OnClickListener {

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
```

### 5.3 Restart the Android Application

The most relevant section is [#3 Run sample implementation on Emulator](https://github.com/the-mac/Tool-Kit/wiki/Android-(Studio)-HowTo#3-run-sample-implementation-on-emulator), and the remaining sections help to familiarize with Android projects in Studio.

Once you have a working emulator, you can start the Android Application. You can do this by selecting the play button on the top right of the IDE.

![Run the Emulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-16%20at%201.18.56%20PM.png)

### 5.4 Add Button listener to application (through xml code)

Here is where you can do the same as Section 5.2, but with one added line of code in the main.xml file and no reference to an OnClickListener in Java code.

```java
package us.the.mac.networking;

import android.app.Activity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;
import android.widget.ToggleButton;

public class NetworkClient extends Activity {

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
    public void onClick(View v) {
        Toast.makeText(this, ipBox.getText(), Toast.LENGTH_LONG).show();
    }
}
```

In the case of the onClick method in NetworkClient.java, if you use the main.xml file instead to reference the click you minimize the code from three added lines in NetworkClient to one added line in main.xml.

![Create an Android Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/shot_3_2.png)

Here is main.xml file with the addition of the onClick property on the "connect" ToggleButton:
```xml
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
            android:textOn="@string/disconnect"
            android:textOff="@string/connect" />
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
```


### 5.5 Restart the Android Application

The most relevant section is [#3 Run sample implementation on Emulator](https://github.com/the-mac/Tool-Kit/wiki/Android-(Studio)-HowTo#3-run-sample-implementation-on-emulator), and the remaining sections help to familiarize with Android projects in Studio.

Once you have a working emulator, you can start the Android Application. You can do this by selecting the play button on the top right of the IDE.

![Run the Emulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-16%20at%201.18.56%20PM.png)


Again, the Android Application will allow you to click on the Connect Button and show the IP Address entered with a Toast (Pop-Up).

### 5.6 Completing the view states management for the application

Adding the following two methods enhances your application, resulting in more control of app UI states (and cleaner code for beginner Android Developers to use).

```java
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
```

To complete the UI design, you will need to ensure the msgBox EditText and send Button enabled properties are false. This allows the sending of a message when connected, but excludes errors of when not connected.

![Select the SDK Version](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/shot_3_3.png)

## 6 Complete Back End (Network Configuration)
The following methods are to be added to the NetworkClient.java file to allow for Wifi Network connectivity.

### 6.1 Client Connection Management

The WifiManager object retrieves the IP Address for the current Wifi connection.


```java
private String getLocalIpAddress() {

    StrictMode.ThreadPolicy policy = new StrictMode.ThreadPolicy.Builder().permitAll().build();
    StrictMode.setThreadPolicy(policy);

    WifiManager wifi = (WifiManager) getSystemService(Context.WIFI_SERVICE);

    // Get WiFi status
    WifiInfo info = wifi.getConnectionInfo();

    return Formatter.formatIpAddress(info.getIpAddress());
}
```

### 6.2 Set up I/O Streams

The Input and Output set up method needed to send data to the Server.

```java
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

    ipAddress = getLocalIpAddress();
}
```

### 6.3 Enable the socket connection

This serves as an on switch to the server connection. The methods setText and setValues are used here to set up the application's connected state.

```java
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
```

### 6.4 Disable the socket connection

This serves as an off switch to the server connection. The methods setText and setValues are used here to set up the application's disconnected state.

```java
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
```

### 6.5 Send the data over the Socket connection

The DataOutputStream object (outToServer) sends messages. The BufferedReader object (inFromServer) reads in a line from the server connection. The methods setText and setValues are used here to set up the application's sending state, which resets to the disconnected state if the app is not able to send.

```java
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
```


### 6.6 Set Up onClick State Management

The following method allows the user to manage the UI/Connection states for the NetworkClient.

When the user clicks the connect button it toggles between the enableConnection and disableConnection methods, and when the user is able to send a message it calls to the sendDataOverConnection method.


```java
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
```

## 7 Run Client application with Wifi Server

### 7.1 Android Application Network Permissions
The following two lines need to be added to the Android Manifest (as children to the manifest tag) in order to acquire Wifi config states and any network (Wifi or otherwise).

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
```

### 7.2 Follow HowTo [Build a Java Server Application (in Eclipse)](https://github.com/the-mac/Tool-Kit/wiki/Java-Server-(Eclipse)---HowTo)

Note: With this guide you can learn the basics of how to run Java TCP Server projects and some other nifty features. The Server is also written in Java source, but runs on a regular [Java Virtual Machine (JVM)](http://en.wikipedia.org/wiki/Java_virtual_machine) instead of Android's [Dalvik Virtual Machine](http://en.wikipedia.org/wiki/Dalvik_(software)). This TCP Server implementation has the following features:  

* Initializes the ServerSocket on port 8888, and retrieves the Server's IP Address.
* Calls the accept() method and waits for the client to connect to the socket.
* Retrieves the socket's input/output streams and opens a reader/writer on them.
* Communicates using the I/O Streams via client by reading/writing from/to socket.

### 7.3 Follow HowTo [Run sample implementation on Actual Device](https://github.com/the-mac/Tool-Kit/wiki/Android-(Studio)-HowTo#4-run-sample-implementation-on-actual-device)
Note: With this guide you can learn the basics of how to run Android projects and some other nifty features.

The most relevant section is [#4.2 Run API Demos sample on Device](https://github.com/the-mac/Tool-Kit/wiki/Android-(Studio)-HowTo#4-run-sample-implementation-on-actual-device), and the remaining sections help to familiarize with Android projects in Studio.

Once you have a working device, you can start the Android Application. You can do this by selecting the play button on the top right of the IDE.

![Run the Emulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202018-07-16%20at%201.18.56%20PM.png)

The Client Application running on the device will look as follows:

![Run Client application on Device](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screenshot_2015-06-03-05-26-41.png)

Note: The IP Address that shows in the ipBox after starting the client is the client's IP Address. With both the Client and Server on the same Wifi Network the IP Address prefix (i.e, 192.168.5.* OR 10.0.0.*) will be the same.

To complete the Client/Server guide follow HowTo [Build a Java Server Application (in Eclipse)](https://github.com/the-mac/Tool-Kit/wiki/Java-Server-(Eclipse)---HowTo)

Once again, the source code for this project can be found [here](https://github.com/the-mac/Tool-Kit/raw/master/MAC%20Guide%20-%20Networking/AndroidClient.zip).