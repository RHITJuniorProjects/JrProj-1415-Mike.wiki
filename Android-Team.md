The **Android Team** is dedicated to developing the Android-side of the Henry Application for Android Phones and Tablets.

###Members
* L.E. Davey - daveyle@
* Ed Goldthorpe - goldthorpe.edward@gmail.com
* Adalyn Johnson - johnsoaa@
* Noah Miller - millerna@
* Tyler Rockwood - rockwotj@
* Austin Willis - willisaj@




                                                 MEMORANDUM
TO:		Henry Project Teams
FROM:           Adalyn Johnson
DATE:		October 5th, 2014
SUBJECT:	Android Component Sprint 2 Integration Meeting

We met on Sunday October 5th, 2014 to talk about our integration process. We decided a plan for integration and a testing plan as well. We needed to discuss the best way to pull data from Firebase and talk about documenting necessary information.  During this meeting, we merged the three projects into one project and removed merging issues. 
•	Plan For Integration –Merge the three feature projects into one project and link the features through communication. Pass information between features.
•	Testing Plan –Visually verify the integration, test the User’s activities, pass dummy data between features, pass real firebase between features 
•	Documentation – Update Sprint Backlog in component feature teams, Repository setup

Integration Repository Setup
1.	Found .gitignore for Android
2.	Deleted current files for .gitignore
3.	Added appropriate .jars for project 

## Preliminary Design

On Android mobile devices, developers will be able to login to Henry and view analytics relating specifically to them as a developer. These analytics can be seen at several different levels - project, milestone, and tasks. Developers will be able to update the status of their assigned tasks on their mobile devices, as well as assign unassigned tasks to themselves. They can use the mobile device development time as well.

The Henry tablet application for Android tablets is built for Team Managers. Unlike the mobile device which gives a developer-level view of analytics, the tablet application will give a team-level view of a project's progress and analytics. Like with the phone app, analytics can be viewed at the project, milestone, and task level. Tasks can be assigned to users, and new tasks can be created and moved into milestones.