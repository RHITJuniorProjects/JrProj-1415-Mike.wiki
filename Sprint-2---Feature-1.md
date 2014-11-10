###[Trello Card](https://trello.com/c/PeCslE54/101-5-f1-user-story-2-1-1-as-a-developer-i-want-to-be-able-to-view-of-list-of-project-teams-that-i-have-worked-on-and-am-on)

###Statuses

Platform: Finished

Android: Finished

iOS: Finished

Web: Finished

QA:Finished

###UI Mock-ups / High-fidelity Prototypes

   -Android: http://ninjamock.com/s/ibnhic
   (only the first page relates to Feature 1)

   -iOS: http://ninjamock.com/s/stmeoy

   -Web: http://ninjamock.com/s/jgehvy
  
Domain Model

![](https://fbcdn-sphotos-h-a.akamaihd.net/hphotos-ak-xpf1/v/t1.0-9/10710579_734009949985810_7034118917265899314_n.jpg?oh=6c1a4e2ec9b727ed3fb50491e926c14d&oe=54C1B7C8&__gda__=1418070690_132c149306d721595d7b9782a55ca8fd)

E-R Diagram

![](https://fbcdn-sphotos-b-a.akamaihd.net/hphotos-ak-xpf1/v/t1.0-9/10616514_734009439985861_2409938334665150457_n.jpg?oh=f5d1110def0be9f1b0c84c03032d426d&oe=54B8D087&__gda__=1422061805_e19bed9fa7a106438cb9570fb88f82c5)

![](http://i.imgur.com/YujqbEH.png)

As proof of concept, you can retrieve a list of the developer's project at [henry371 firebase](https://henry371.firebaseapp.com/)


Automated Test Plan
Our test plan consists of two elements describing our process; what we are going to test and how we will test it. To make things simple we have given a bulleted list of the main points of each element with further descriptions below if needed.

What:

•	
In order to determine all of the possible combinations of movements between views, we will create a graph with the views as vertices and the different view paths as edges. (An example is given below.)

•	
Along with the graph, each page may have features such as a search bar that will need to be tested. Those will be added to the graph in order to determine other paths to test as well.

•	
We will determine the common paths that will be taken most often by users in order to test those more heavily.

•	
Once the most heavily travelled paths are found, we will then go back through the graph and make sure we have a test for each edge (possibly travelling both directions).

 
![](http://imgur.com/qDsltca.jpg)

How:

•	In order to test the GUI elements on a regular basis, we will have Jenkins re-run all automated tests during each commit. This will ensure that buggy GUI code is not submitted to the server without prior warning.

•	Upon failure of a test, Jenkins will email (or notify in a commit error message) the person who committed the code, notifying them of the failed test.

•	The QA team will also be CC’d on all emails in order to track bug progress.


An example Sikuli script that we will use to test the GUI elements of the Android platform is given below.

The code will run the following steps on the GUI starting at the Project Teams page:

1.	Select Project Team 1

2.	View Milestones of Project Team 1

3.	Select Milestone 2

4.	View Tasks of Milestone 2

5.	Select Task 1

6.	Check if Task 1 description exists

7.	Return to Milestone 2 Task List

8.	Return to Milestone 2 Description

9.	Return to Project Team 1 Milestone List

10.	Return to Project Team 1 Description

11.	Return to Project Team List

12.	Select Project Team 2

13.	View Milestones of Project Team 2

14.	Select Milestone 2

15.	Check if Milestone 2 description exists

Images (such as buttons or clickable text) will be represented by brackets { } containing the image description.
1.	Click( {Project Team 1} )

2.	Click( {View Milestones} )

3.	Click( {Milestone 2} )

4.	Click( {View Tasks} )

5.	Click( {Task 1} )

6.	Exists( {Task 1 Description Text} )

7.	Click( {Return Button} )

8.	Click( {Return Button } )

9.	Click( {Return Button } )

10.	Click( {Return Button } )

11.	Click( {Return Button } )

12.	Click( {Project Team 2} )

13.	Click( {View Milestones} )

14.	Click( {Milestone 2} )

15.	Exists( {Milestone 2 Description Text} )


##Viewing Analytics Activity Diagram
![Viewing Analytics Activity Diagram](http://oi59.tinypic.com/2eoaamq.jpg)

##[Use-Case](https://trello-attachments.s3.amazonaws.com/541048d67cf9091d1d71780d/5422150f20fb7f115c7ed02a/9f71bb85f68d8881a6500b82c15e21bc/Use_Case_2.pdf)