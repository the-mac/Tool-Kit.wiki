### This MAC Guide describes how to create your first Java application using the Eclipse IDE.

Prerequisites for this guide are HowTo:
* [Build a Java Application (in Eclipse)](https://github.com/the-mac/Tool-Kit/wiki/Java-(Eclipse)---How-To)

In this guide, you will be covering the following topics:
* [Creating a project by copying and pasting source code](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo#1-set-up-eclipse-environment-for-android)
* [Running the Server implementation](https://github.com/the-mac/Tool-Kit/wiki/Android-(Eclipse)--HowTo#1-set-up-eclipse-environment-for-android)

## 1 Paste Java project

### 1.1 Copy source code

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

### 1.2 Paste the source code

Paste the source code by right clicking in the Package Explorer and pasting the copied content.

![Paste Source](http://cse.spsu.edu/cslab/tutors/Tutorials/Java/template_imgs/shot_0_1.png)

### 1.3 First project created

Your project is now generated for you in the package explorer, with the following project structure.

![First Project](http://cse.spsu.edu/cslab/tutors/Tutorials/Java/template_imgs/shot_0_1_1.png)

## 2 Run the Server project

Now that you have a project, you can now run your Server application. To start the Java Application, select your project by right click on it, Then select Run-As-> Java Application . You should get the following result:

       This program creates a yard to a specific size...
       The area of the yard is 0.0

## 3 Running the Client Application (As an Android/iOS Programmer)

### 3.1 Edit the Source Code

Adding the following changes to the existing source code and you will get an output showing a Yard Area.

       double yardLength = 10.0, yardWidth = 10.0, yardArea = 0.0;
			
### 3.2 Run the Client Project

To start the Java Application, select your project by right click on it, Then select Run-As-> Java Application . You should get the following result:

       This program creates a yard to a specific size...
       The area of the yard is 100.0