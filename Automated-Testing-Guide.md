#Automated UI Testing Instructions:

##Sikuli Setup:

We automated our UI testing using a program called Sikuli. Sikuli is a program that uses image recognition to identify and control GUI components within your program. You can download Sikuli [here](http://www.sikuli.org/download.html). It should have a simple install process. To get familiar with using Sikuli we suggest following the a few of the tutorials [here](http://doc.sikuli.org/tutorials/). 

The code for the tests that we have written over the course of product development can be found on the project github account [here](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/tree/master/Code/QA).

##Code Review Procedure:

The usual procedure that we follow for doing code reviews and just testing in general is to wait until the monday night that the sprint was due.  Teams are supposed to have their stuff done before then so that we have time to test but that usually doesn't happen.  So for the code reviews, we go through all of the code that the component team has written for that sprint and check it against our code review checklist that we have.  Essentially just checking the code to make sure their using good practices (no magic numbers, etc.).  After we have completed code reviews and automated testing, we always do exploratory testing on the app to just make sure everything is functioning how it should.  Throughout the testing process we keep a running list of any bugs that we encounter.  When we're finished we turn that list into a more detailed bug report with details on how we produced each bug so that we can go back and replicate them to see what is happening.  Once the document is completed we post it onto the Wiki and notify the respective component team.

##Web Setup:

To run tests for the web application, all you need to do is open the website in the browser of your choice (and possibly the firebase website for the application). The web address for the testing website is https://henry-test.firebaseapp.com/ and the firebase website is https://henry-test.firebaseio.com/. Most tests should have instructions on how the website and firebase should be configured before running the tests written as comments in the code.

** **Important** ** The tests in the github repository were written for a Google Chrome browser with non-default themes. This may affect some of the tests. Also, tests are very dependent on network latency. A slow connection and slow loading times may cause the program to falsely fail. If this becomes a frequent occurrence, you may need to add a wait(x) statement in between steps (where x is the number of seconds you want to wait) in order to give the network time to load the data.

##Android Setup:

In order to run the tests for the Android app, an emulator is used to run the app which can then be accessed by Sikuli. This is done using an Android SDK plugin for eclipse. To download and install this, you can go to http://developer.android.com/sdk/installing/installing-adt.html, and download and configure the SDK.

From this you should create an emulator with the following specifications:
* Device: Nexus 4 (4.7”, 768x1280: xhdpi)
* Target: Android 5.0 – API Level 21
* CPU/ABI: ARM(armeabi-v7a)
* Keyboard: checked
* Skin: Skin with dynamic hardware control
* Front Camera: None
* Back Camera None
* Memory Options: RAM:768 VM Heap: 64
* Internal Storage: 200


####Writing Sikuli Scripts for Android
* First Open eclipse and run the project with the above specifications for the emulator
* Log in as a user
* With both Sikuli and the app open, navigate to the specified feature, write your sikuli commands (mostly click(Screenshot image of clicked button here)
* When you arrive to the specified feature use<br> 
if exists(picture of feature here):<br>
         print("It worked.")<br>
else:<br>
         print("It failed.")<br>

**Note** you may need to add wait(# of seconds) commands to allow the emulator to catch up.

The app’s code can be downloaded from the android section of the github repository here. Import the code into eclipse and run it using the emulator before running the Sikuli script. 

##iOS Setup:

To run tests for the iOS app, you must be using a Mac machine or run Sikuli on a non-Mac machine and have it interact with the VM that can simulate the iOS app. In order to actually run the tests, open the project using Xcode and click run to launch Xcode’s iPhone emulator. This will then allow you to run the scripts. Writing the scripts in Sikuli is then identical to writing them for any other application that you are testing as explained in the tutorials.

####Writing Sikuli Scripts for iOS
* Open Mac VM
* pull app code from github and open in xcode
* run the code on the emulator
* Log in as a user (I usually start scripts already logged in to save time)
* open Sikuli on your windows machine (haven't been able to get Sikuli to run on any Mac)
* With both Sikuli and the app open, navigate to the specified feature, write your sikuli commands (mostly click(Screenshot image of clicked button here)
* When you arrive to the specified feature use<br> 
if exists(picture of feature here):<br>
         print("\<Feature name\> worked.")<br>
else:<br>
         print("ERROR: \<Feature Name\> failed.")<br>

** **Note** ** It is possible that you will need to add “wait()” statements in the code in order to give everything time to load so that the script can properly test the app.


##Platform Metrics Script Testing:
 
The metrics testing framework for the platform team is located in the GitHub repository [here](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/tree/master/Code/Platform). Currently there are several tests as well as util.py and test_base.py that are used in the tests. Additional functions can be added to the util.py file and additional metrics tests can be created and added to this folder as needed. When creating a new test, be sure to follow the format of the current tests in terms of imports and class declaration.
 
In order to run the tests, open GitBash* and ssh to csse@henry-node-server.csse.rose-hulman.edu using the password ‘platform’ to connect. Once connected to the server, go to JrProj-1415-Mike (‘cd JrProj-1415-Mike’) and run the command ‘git pull’ to update the repository. Once the repository is up to date, go to the SystemTest folder (‘cd Code/Platform/SystemTest’). At this point, in order to run the tests, type ‘python -m unittest discover’ and press Enter. This will run all of the tests and provide details of any failures. These tests are run on the henry-qa firebase (https://henry-qa.firebaseio.com) which can be inspected to gather additional information if failures do occur. Once the tests have been run, type ‘exit’ and press Enter to terminate the connection with the server.
 
*to install GitBash, go to http://git-scm.com/downloads and download the latest version.