##  **Preliminary Design and Explanation**

Web site link -> https://henry-test.firebaseapp.com/

**Web Team** - Mark Hein, Jordan LaShomb, Daniel Hason, Michael Royappa, Christopher Lambert and David Robinson. 

**Deployment Documentation**
The first step is to clone the henry repository from github.

`git clone https://github.com/RHITJuniorProjects/JrProj-1415-Mike.git`

To deploy the website to firebase, you need to install the firebase node module.

To begin, [install nodejs] (http://nodejs.org/download)

Nodejs should comes with npm (Node Package Manager)

with the terminal, in the Web directory, type

`path/to/web$ npm install firebase`

in the firebase.json file, enter the firebase name for your henry database at the firebase key

firebase.json:

`{`

`    "firebase":"my-firebase-name"`

`    ....`

`}`

Now to deploy the website, run the shell script called deploy.sh
`./deploy.sh`

## Winter Features
### [Sprint 5 Feature 1] (https://github.com/RHITJuniorProjects/JrProj-1415-Mike/wiki/Sprint-5-Feature-1)
### [Sprint 5 Feature 2] (https://github.com/RHITJuniorProjects/JrProj-1415-Mike/wiki/Sprint-5-Feature-2)
### [Sprint 5 Feature 3](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/wiki/Sprint_5_Feature_3)

### [Sprint 5 Feature 4](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/wiki/Sprint_5_Feature_4)
### [Sprint 5 Feature 5](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/wiki/Sprint-5-Feature-5)
### [Sprint 5 Feature 6](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/wiki/Sprint-5-Feature-6)

### [Sprint 7 Display Points](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/wiki/Sprint-7-feature-1)
### [Sprint 7 Feature 2](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/wiki/Sprint-7-Feature-2)

### [Sprint 8 Feature 1 (Leader Board)](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/wiki/Sprint-8-Feature-1-(Leaderboard))
### [Sprint 8 Feature 2 (Create Bounties)](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/wiki/Sprint-8-Feature-2)
### [Sprint 8 Usability Lab](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/wiki/Sprint-8-Usability-Lab)

**Fall Term: Initial Home Page and Basic Layout**

We have a top bar which has navigation links to the four pages - home, teams, milestones and tasks. Also on the top bar there is a search bar which does nothing at this time.  The home page right now is plain and just has the name of the product on the page.  

**Feature 1** - As a developer, I want to be able to view a list of the project teams that i have worked on and/or worked on.

**Design**

<a href="http://tinypic.com?ref=mt8s55" target="_blank"><img src="http://i58.tinypic.com/mt8s55.png" border="0" alt="Image and video hosting by TinyPic"></a>

















**Explanation**

For feature 1 we design an interactive web page that has closable tabs for the projects in production, maintenance and closed sections.  In the web page there are buttons which will redirect the user to the page of the milestones for the project, right now they are go to the one milestone page we have right now. 

**Feature 2** - As a user, I want to be able to see a list of milestone/sprints for my project team.

**Design**
<a href="http://tinypic.com?ref=2rfbsxf" target="_blank"><img src="http://i59.tinypic.com/2rfbsxf.png" border="0" alt="Image and video hosting by TinyPic"></a>

**Explanation**

For feature 2 we design an interactive web page that has closable tabs for the milestone in production, maintenance and completed sections.  In the web page there are buttons which will redirect the user to the page of the tasks for the project, right now they are go to the one tasks page we have right now. 













**Feature 3** - As a user, I want to be able to see a list of Task for my milestone/tasks

**Design**

<a href="http://tinypic.com?ref=723pmp" target="_blank"><img src="http://i57.tinypic.com/723pmp.png" border="0" alt="Image and video hosting by TinyPic"></a>


**Explanation**

For feature 2 we design an static web page which displays a list of tasks.  In the table the task name is displayed, the assigned user and the story points associated with it tasks.  For now we have just input data into the table not pull from the database.  



## **System Sequence Diagrams for the Sprint**

### Feature 1
<a href="http://tinypic.com?ref=2jfiqdc" target="_blank"><img src="http://i57.tinypic.com/2jfiqdc.png" border="0" alt="Image and video hosting by TinyPic"></a>

### Feature 2
<a href="http://tinypic.com?ref=2efj52c" target="_blank"><img src="http://i62.tinypic.com/2efj52c.png" border="0" alt="Image and video hosting by TinyPic"></a>

### Feature 3
<a href="http://tinypic.com?ref=2lc659k" target="_blank"><img src="http://i60.tinypic.com/2lc659k.png" border="0" alt="Image and video hosting by TinyPic"></a>

