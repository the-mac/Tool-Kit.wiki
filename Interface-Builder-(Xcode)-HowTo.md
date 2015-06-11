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

### 5.1 Working with Constraints

The easiest way to add, edit, or remove constraints is to use the visual layout tools in Interface Builder. Creating a constraint is as simple as Control-dragging between two views, or to add multiple constraints at once, you simply use the various pop-up windows.

#### Adding Constraints

When you drag out an element from the Object Library and drop it on the Interface Builder canvas, it starts out unconstrained to make it easy to prototype your interface by dragging elements around. If you build and run without adding any constraints to an element, you’ll find that Interface Builder fixes the element’s width and height, and pins its position relative to the top left corner of the superview; this means that resizing the window doesn’t move or resize the elements. To make your interface react correctly to changes in size or orientation, you need to start adding constraints.

Important: Although Xcode does not generate a warning or an error when you build a user interface that does not have appropriate constraints, you should not ship your application in such a state.
There are several ways to add constraints depending on the level of precision you want and the number of constraints you want to add at a time.

#### Adding Constraints with Control-Drag
The fastest way to add a constraint is by holding down the Control key and dragging from a view on the canvas, much like the way you create links to outlets or actions. This Control-drag method is a quick, precise tool for creating a single constraint when you know exactly what type of constraint you want and where you want it.

You can Control-drag from an element to itself, to its container, or to another element. Depending on what you drag to and which direction you drag in, Auto Layout limits the possibilities of constraints appropriately. For example, if you drag horizontally to the right from an element to its container, you have the options to pin the element’s trailing space or to center it vertically in the container.

../Art/trailing_2x.png
tip icon
Tip: To select multiple constraints at a time from the Control-drag menu, hold down the Command or Shift key.
#### Adding Constraints with Align and Pin Menus
You can also add constraints using the Auto Layout menu, which resides on the Interface Builder canvas.

../Art/al_menu_2x.png
In addition to adding constraints for alignment or spacing, you can also use this menu to resolve layout issues, and determine constraint resizing behavior.

../Art/al_menu_callouts.png
Align. Create alignment constraints, such as centering a view in its container, or aligning the left edges of two views.
Pin. Create spacing constraints, such as defining the height of a view, or specifying its horizontal distance from another view.
Issues. Resolve layout issues by adding or resetting constraints based on suggestions (see Resolving Auto Layout Issues).
Resizing. Specify how resizing affects constraints .
../Art/align_and_pin_menus_2x.png
Constraint options that require multiple elements are disabled if you have only a single element selected.

bullet
To add a constraint from the Align or Pin menu
Adding Missing or Suggested Constraints
Use the Issues menu to add constraints if you need a starting point for your layout, or if you need to make a lot of changes quickly.

If you need to add a large set of constraints to describe your interface layout and you don’t want to add constraints one at a time, choose Issues > Add Missing Constraints to add a nonambiguous set of constraints. This command infers constraints based on where things are laid out.

If you need to revert to a set of constraints without errors, or you just want to start over, choose Issues > Reset to Suggested Constraints to remove erroneous constraints and add a nonambiguous set of constraints. This is equivalent to Clear Constraints followed by Add Missing Constraints.

#### Editing Constraints

You can change the constant, relation, and priority of a constraint. You can edit these properties either by double-clicking the constraint on the canvas and editing the value, or by selecting the constraint and using the Attributes inspector. You cannot, however, change the type of a constraint (for example, you can’t change a width constraint into a height constraint).

#### Deleting Constraints

Delete any constraint at any time by selecting it on the canvas or in the outline view and pressing the Delete key.


Note: Check out [Working with Constraints in Interface Builder](https://developer.apple.com/library/mac/documentation/UserExperience/Conceptual/AutolayoutPG/WorkingwithConstraints/WorkingwithConstraints.html) for more detail on this configuration process (or for troubleshooting).

## 6 Run iOS Interfaces project on Simulator

### 6.1 Follow HowTo [Build an iOS Application (in Xcode)](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo)

Note: With this guide you can learn the basics of how to work with iOS Xcode projects and some of Xcode's nifty features. 

The most relevant section is [#3 Run sample implementation on Simulator](https://github.com/the-mac/Tool-Kit/wiki/iOS-(Xcode)-HowTo#23-starting-simulator-and-running-uicatalog), and the remaining sections help to familiarize with iOS projects in Xcode.

### 6.2 Start Simulator and Run iOS Interfaces

The Simulators are ready to be started for the iOS Interfaces App, but you need to select which one you would like to use:

![Run Interfaces](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.15.47%20PM.png)

Go to the "Product" Menu, and select Run (or press the Run "&#x25b6;" Button at the top of Xcode) to run the application

![Build and Run](https://raw.githubusercontent.com/the-mac/Tool-Kit/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-04%20at%207.16.14%20PM.png)

The Interfaces Application running on the Simulator will currently look as follows:

![Running on Simulator](https://github.com/the-mac/Tool-Kit/blob/master/MAC%20Guides%20-%20Wiki%20Resources/images/Screen%20Shot%202015-06-10%20at%2011.04.23%20PM.png)

Note: On the iPhone 6 the views are not fully on screen. In the next section we will take care of this iOS Universal layout problem by adding constraints.

## 7 Connecting UI To Source Code


### 7.1 IBOutlets: exposing interface elements as properties in ViewController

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