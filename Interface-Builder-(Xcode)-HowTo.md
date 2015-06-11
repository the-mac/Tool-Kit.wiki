## This MAC Guide describes how to design iOS apps using Interface Builder.
The version of iOS used in this guide is 6 in Xcode IDE 6.1.1+.

Prerequisites for this guide are HowTo:
* [Build a Objective-C Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/Objective-C-(Xcode)-HowTo)
* [Build an iOS Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo)

In this guide, you will be covering the following topics:
* [Set Up iOS Project](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo#1-set-up-ios-project)
* [Run iOS Interfaces project on Simulator](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo#2-run-ios-interfaces-project-on-simulator)
* [Creating User Interface (UI)](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo#3-creating-user-interface-ui)
* [Run iOS Interfaces project on Simulator](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo#4-run-ios-interfaces-project-on-simulator)
* [Converting UI To Universal](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo#5-converting-ui-to-universal)
* [Run iOS Interfaces project on Simulator](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo#6-run-ios-interfaces-project-on-simulator)
* [Connecting UI To Source Code](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo#7-connecting-ui-to-source-code)
* [Run Interfaces project (on iPhone OR iPad)](https://github.com/the-mac/Tool-Kit/wiki/Interface-Builder-%28Xcode%29-HowTo#8-run-interfaces-project-on-iphone-or-ipad)

The source code for this project can be found [here](https://github.com/the-mac/Tool-Kit/raw/master/MAC%20Guides%20-%20Wiki%20Resources/iOS%20Interfaces.zip).

The guide concludes with an iOS IB project that displays UI components on the screen (for iPhone, iPod,  and iPad devices).


## 1 Set Up iOS Project 


### 1.1 Create an iOS Project

Once you can execute the Xcode 6.1.1+ file, it will prompt you to create/select a project.

![Create a project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/XCodeProjectCreation.png)

Select the "Create a new Xcode Project" option. Then select under the iOS section "Application", next select "Single View Application".

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%202.31.35%20AM.png)

Finally provide a Name in the box labeled Product Name, by the name "iOS Interfaces", the Language can be "Objective-C OR Swift" and the Devices set to "Universal".

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2010.42.02%20PM.png)

Click Next to move on to selecting a location for the Application source code.

![Create an iOS Project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-08%20at%202.25.10%20AM.png)



## 2 Run iOS Interfaces project on Simulator

### 2.1 Follow HowTo [Build an iOS Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo)

Note: With this guide you can learn the basics of how to work with iOS Xcode projects and some of Xcode's nifty features. 

The most relevant section is [#3 Run sample implementation on Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#23-starting-simulator-and-running-uicatalog), and the remaining sections help to familiarize with iOS projects in Xcode.

### 2.2 Start Simulator and Run iOS Interfaces

The Simulators are ready to be started for the iOS Interfaces App, but you need to select which one you would like to use:

![Run Interfaces](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.15.47%20PM.png)

Go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.16.14%20PM.png)

The Interfaces Application running on the Simulator will currently look as follows:

![Running on Simulator](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.17.33%20PM.png)



## 3 Creating User Interface (UI)


### 3.1 Examine Interface Builder (IB)

When we created the project, XCode added a Main.storyboard file to our project. The StoryBoard contains the views for the ViewController class. If you click on this Main.storyboard file, XCode will change the Editor Area to the Interface Builder Designer:

![Examine Interface Builder](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2010.45.40%20PM.png)

Note: On the right hand side of Xcode and IB is the Identity Inspector. You may notice the reference  to the Main.storyboard is the name of the currently selected Storyboard. At the bottom of the Identity Inspector is the library of Views/Components that can be added to the Storyboard. Soon, you will drag 3 UI elements onto the StoryBoard. These UI elements will consist of a "UILabel", a "UITextField" and a "UIButton". 

### 3.2 Adding Label To Interface Builder Designer

 We can find the first component in the library faster by typing "Label" in the search box.

![Examine Interface Builder](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2010.58.33%20PM.png)


We can then begin dragging the first element onto the IB, which will look as follows:

![Examine Interface Builder](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2010.56.36%20PM.png)

Note: The Label is lined up horizontally within the ViewController during the drag, and this will be very important in a later step.



Lastly, we can double click and edit the first element's text to say "All text will be dropped here", which will initially look as follows:

![Edit Label](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2010.57.05%20PM.png)

### 3.3 Adding Text Field To Interface Builder Designer

 We can find the second component in the library faster by typing "Text" in the search box. What you may also notice is that when clicking on the element in the library there is a note/documentation attached to components.

![Find Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2010.59.25%20PM.png)


We can now begin dragging the second element onto the IB, which will look as follows:

![Adding Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2011.01.10%20PM.png)

Note: The Label is also lined up horizontally within the ViewController during the drag, but this time we make sure the Text Field is the same width as the Label with the note, by dragging the right edge to align with the right edge of the Label.



### 3.4 Adding Button To Interface Builder Designer

The last component can also be searched for in the library by typing "Button" in the search box. Once found, we can begin dragging the last element onto the IB, which will look as follows:

![Examine Interface Builder](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2011.01.46%20PM.png)

Note: The Button will also be lined up horizontally within the ViewController, but this time we make sure the Button is the same width as the Label and Text Field. We do this by dragging the right edge to align with the right edge of the Label and Text Field, which would look as follows:

![Examine Interface Builder](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2011.01.55%20PM.png)


Lastly, we can double click and edit the last element's text to say "Drop Text", which will look as follows:

![Drop Text](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2011.02.12%20PM.png)

## 4 Run iOS Interfaces project on Simulator

### 4.1 Follow HowTo [Build an iOS Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo)

Note: With this guide you can learn the basics of how to work with iOS Xcode projects and some of Xcode's nifty features. 

The most relevant section is [#3 Run sample implementation on Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#23-starting-simulator-and-running-uicatalog), and the remaining sections help to familiarize with iOS projects in Xcode.

### 4.2 Start Simulator and Run iOS Interfaces

The Simulators are ready to be started for the iOS Interfaces App, but you need to select which one you would like to use:

![Run Interfaces](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.15.47%20PM.png)

Go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.16.14%20PM.png)

The Interfaces Application running on the Simulator will currently look as follows:

![Running on Simulator](https://github.com/the-mac/Tool-Kit/blob/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2011.04.23%20PM.png)

Note: On the iPhone 6 the views are not fully on screen. In the next section we will take care of this iOS Universal layout problem by adding constraints.

## 5 Converting UI To Universal

The easiest way make you UI Universal is by using constraints. And the easiest way to add, edit, or remove constraints is to use the visual layout tools in Interface Builder. Creating a constraint is as simple as Control-dragging between two views, which includes the default view provided.

### 5.1 Working with Constraints

When you drag out an element from the Object Library and drop it on the Interface Builder canvas, it starts out unconstrained to make it easy to prototype your interface by dragging elements around. If you build and run without adding any constraints to an element, you’ll find that Interface Builder fixes the element’s width and height, and pins its position relative to the top left corner of the superview; this means that resizing the window doesn’t move or resize the elements. To make your interface react correctly to changes in size or orientation, you need to start adding constraints.

#### Adding Spacing Constraints with Control-Drag
The fastest way to add a constraint is by holding down the Control key and dragging from a view on the canvas. You can Control-drag from an element to itself, to its container, or to another element.

In the case of the Button and the Text Field (below), we will Control-drag to another element, to make the spacing between them a constraint:

![Button and the Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-11%20at%203.29.39%20AM.png)

Note: Here, we are draging between two elements, to pin the element’s to each other vertically in the container.

![Button and the Text Field Constraint](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-11%20at%202.52.26%20AM.png)

Note: This Control-drag method is a quick, precise tool for creating a single constraint when you know exactly what type of constraint you want and where you want it.


#### Adding Remaining Spacing Constraints
In the case of the Label and the Text Field (below), we will again Control-drag between elements, to make the spacing between them a constraint:

![Label and the Text Field](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-11%20at%202.53.04%20AM.png)

Once this operation is complete, all three views will be vertically spaced from each other:

![Label and the Text Field Constraint](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-11%20at%202.53.18%20AM.png)

Note: This set of constraints brings us one step close to completing the UI design in IB.

### 5.2 Follow HowTo [Build an iOS Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo)

Note: With this guide you can learn the basics of how to work with iOS Xcode projects and some of Xcode's nifty features. 

The most relevant section is [#3 Run sample implementation on Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#23-starting-simulator-and-running-uicatalog), and the remaining sections help to familiarize with iOS projects in Xcode.

### 5.3 Start Simulator and Run iOS Interfaces

The Simulators are ready to be started for the iOS Interfaces App, but you need to select which one you would like to use:

![Run Interfaces](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.15.47%20PM.png)

Go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.16.14%20PM.png)

The Interfaces Application running on the Simulator will currently look as follows:

![Running on Simulator](https://github.com/the-mac/Tool-Kit/blob/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2011.04.23%20PM.png)

Note: On the iPhone 6 the views are not fully on screen. In the next section we will take care of this iOS Universal layout problem by adding alignment constraints.


### 5.4 Adding Alignment Constraints with Control-Drag

#### Adding Alignment Constraint
In the case of the Button and the Background View (below), we will Control-drag to the background, to make the alignment within the container a constraint:

![Button and the Background](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-11%20at%202.51.35%20AM.png)

Note: Here, we are dragging between the button and the view it sits on (or container), to pin the element within the view horizontally centered.

![Button and the Background Constraint](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-11%20at%202.51.48%20AM.png)


#### Adding Remaining Alignment Constraints
In the case of the Text Field and the Background View (below), we will Control-drag to the background, to make the alignment within the container a constraint:

![Text Field and the Background](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-11%20at%202.56.25%20AM.png)

Note: Here, we are dragging between the Text Field and the view it sits on (or container), to pin the element within the view horizontally centered.

![Text Field and the Background Constraint](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-11%20at%202.56.45%20AM.png)

And, finally in the case of the Label and the Background View (below), we will Control-drag to the background, to make the alignment within the container a constraint:

![Label and the Background](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-11%20at%202.42.51%20AM.png)

Note: Here, we are dragging between the Label and the view it sits on (or container), to pin the element within the view horizontally centered (in any Orientation/Rotation).

![Label and the Background Constraint](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-11%20at%202.43.09%20AM.png)

### 5.5 Follow HowTo [Build an iOS Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo)

Note: With this guide you can learn the basics of how to work with iOS Xcode projects and some of Xcode's nifty features. 

The most relevant section is [#3 Run sample implementation on Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#23-starting-simulator-and-running-uicatalog), and the remaining sections help to familiarize with iOS projects in Xcode.

### 5.6 Start Simulator and Run iOS Interfaces

The Simulators are ready to be started for the iOS Interfaces App, but you need to select which one you would like to use:

![Run Interfaces](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.15.47%20PM.png)

Go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.16.14%20PM.png)

The Interfaces Application running on the Simulator will currently look as follows:

![Running on Simulators](https://github.com/the-mac/Tool-Kit/blob/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%209.16.36%20PM.png)

Note: On all devices the views show on screen as expected, and this is exactly what it means to use iOS' Universal layout configuration.

#### Editing Constraints

You can change the constant, relation, and priority of a constraint. You can edit these properties either by double-clicking the constraint on the canvas and editing the value, or by selecting the constraint and using the Attributes inspector. You cannot, however, change the type of a constraint (for example, you can’t change a width constraint into a height constraint).

Note: Although Xcode does not generate a warning or an error when you build a user interface that does not have appropriate constraints, you should not ship your application in such a state.
There are several ways to add constraints depending on the level of precision you want and the number of constraints you want to add at a time. Check out [Working with Constraints in Interface Builder](https://developer.apple.com/library/mac/documentation/UserExperience/Conceptual/AutolayoutPG/WorkingwithConstraints/WorkingwithConstraints.html) for more detail on this configuration process (or for troubleshooting).

## 7 Connecting UI To Source Code
When connecting the UI (View) to the Source (Controller), we will use Actions, and Outlets. These IB items can be added to the source files by dragging and dropping. The first step to allowing this to happen is showing multiple editing panes. We do this by clicking the "Show the Assistant Editor" icon:

![Show the Assistant Editor](https://github.com/the-mac/Tool-Kit/blob/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-11%20at%203.19.29%20PM.png)

#### Actions
Commonly known as IBActions, handle user interaction in UIViewControllers

#### Outlets
Commonly known as IBOutlets, expose interface elements as properties in UIViewControllers

### 7.1 Creating an IBAction
Our first step to connecting the UI (View) to the Source (Controller), is to create an Action. In .swift and .m source files for Swift and Objective-C applications (respectively) an Action can be created simply by dragging from a component in IB to the source file:

![Adding Actions](https://github.com/the-mac/Tool-Kit/blob/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-11%20at%203.22.28%20PM.png)

The difference lies within the syntax that is generated.

With Swift it will look as follows:
    
    @IBAction func dropText() { //INSIDE OF ViewController.swift
        ...
    }
    
With Objective-C it will look as follows:
    
    - (IBAction)dropText; //INSIDE OF ViewController.h


	- (IBAction)dropText { //INSIDE OF ViewController.m
    	...
    }

The second step to creating this action is to declare its properties:

![Adding Action Properties](https://github.com/the-mac/Tool-Kit/blob/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-11%20at%203.24.58%20PM.png)

Note: We choose to make the connection Type "Action" and set the arguments to "None".

![Adding Action Marker](https://github.com/the-mac/Tool-Kit/blob/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-11%20at%203.25.50%20PM.png)

Note: You may also notice that the Action that is generated is accompanied by a marker on the left. This marker (or dot) tell us that the marked item is connected to IB.

### 7.2 IBOutlets: exposing interface elements as properties in ViewController
The first step to connecting the UI (View) to the Source (Controller), is to create an Outlet. In .swift and .m source files for Swift and Objective-C applications (respectively) an Outlet can be created simply by dragging from IB to the source file:

![Adding Outlets](https://github.com/the-mac/Tool-Kit/blob/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%209.16.36%20PM.png)

The difference lies within the syntax that is generated.

With Swift it will look as follows:
    
    @IBOutlet weak var droppedText: UITextField!
    
With Objective-C it will look as follows:
    
    @property (weak, nonatomic) IBOutlet UITextField *droppedText;

Now all we have to do is to hook up the user interface elements to our code so we can change what is displayed via code. This is a two step process:

-First we have to expose these elements to ViewController.m as properties and give them names so that we can refer to these elements from ViewController.m.

-Secondly, we have to handle the action of the user clicking the button and changing the images in the DieViews.

Ok, so let’s do the first:

We can expose the UI elements we’ve created through Interface Builder by simply dragging and dropping. In the Navigator Pane, make sure that you’ve got ViewController.XIB selected so you should be seeing your user interface in the Editor Area. Next, make sure you have the Assistant Editor turned on so that your Editor Area is split into two panes.

The left pane is the user interface and the right pane is ViewController.h.

You’ll end up with something like this on your screen:
![Create a project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/XCodeProjectCreation.png)


### 7.2 XCode Adding IBOutlet in Assistant Editor View

If you don’t have ViewController.h in the right pane, you can use the jump bar or the button in the corner of the right pane to select it.

Once you see that on your screen, it’s time to hold the “control” key, click on the sum UILabel item in the Objects list of Interface Builder and drag it over to the right pane, letting go right underneath the “@interface” heading.

You should see something like this:

![Create a project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/XCodeProjectCreation.png)

### 7.3 XCode Adding IBOutlet in Assistant Editor View

When you let go, a little dialog will popup where you can name the IBOutlet that you just created. I’ve named it “sumLabel”.

### 7.4 XCode Adding IBOutlet in Assistant Editor View

![Create a project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/XCodeProjectCreation.png)

Repeat the steps above to create an IBOutlet for both DieViews.

XCode Adding IBOutlet in Assistant Editor View
![Create a project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/XCodeProjectCreation.png)

Remember to import “DieView.h” so that the class is recognized! (see below)
Your ViewController.h file should end up looking something like this:

### 7.5 XCode Adding IBOutlet in Assistant Editor View
![Create a project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/XCodeProjectCreation.png)

IBOutlets
You just created some IBOutlets to expose the Interface Builder elements to code. Essentially, you’re creating some properties that has an IBOutlet designation to indicate that they’re to be assigned from Interface Builder.

The drag and drop technique that you used to create them is just one of a few ways in which you can hook up Interface Builder elements to IBOutlet properties. An alternative is that you can manually type out the IBOutlet properties in ViewController.h and then just assign the UI Elements to these outlets through Interface Builder.

The next step is to handle the scenario when the user taps the “Roll” button.

IBActions: Handling user interaction in ViewController

In order to add an event handler to our code to handle the button click, we can use the drag and drop technique again except this time, make sure that ViewController.m is opened on the right pane because remember, implementation code goes in the implementation file.

### 7.6 XCode Adding IBAction in Assistant Editor View
![Create a project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/XCodeProjectCreation.png)

Once you have ViewController.xib opened on the left pane and ViewController.m opened on the right pane, you can once again hold down the ‘control’ key, click the button in the Objects list and drag to the right pane. Let go in a free area and you’ll get a popup to give your IBAction a name. I named mine “rollButtonClicked”.

### 7.7 XCode Adding IBAction in Assistant Editor View
![Create a project](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/XCodeProjectCreation.png)

IBActions
Just like IBOutlets are just properties specifically labeled to work with Interface Builder, IBActions are methods that are specially labeled to work with Interface Builder.
So now we’ve created a method to handle the scenario of a user clicking the button. Let’s write the code for our method!


## 8 Run Interfaces project (on iPhone OR iPad)

### 8.1 Follow HowTo [Build an iOS Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo)

Note: With this guide you can learn the basics of how to work with iOS Xcode projects and some of Xcode's nifty features. 

The most relevant section is [#3 Run sample implementation on Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#23-starting-simulator-and-running-uicatalog), and the remaining sections help to familiarize with iOS projects in Xcode.

### 8.2 Start Simulator and Run iOS Interfaces

The Simulators are ready to be started for the iOS Interfaces App, but you need to select which one you would like to use:

![Run Interfaces](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.15.47%20PM.png)

Go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.16.14%20PM.png)

The iOS Interfaces Application running on the different devices will look as follows:

![Running on Device](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%209.17.34%20PM.png)


Once again, the source code for this project can be found [here](https://github.com/the-mac/Tool-Kit/raw/master/MAC%20Guides%20-%20Wiki%20Resources/iOS%20Interfaces.zip).