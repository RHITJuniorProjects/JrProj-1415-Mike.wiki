####  The following is a list of links to visual representations of the standard layout of FireBase:

[Annotated FireBase Visual Guide, Feb 17, 2015](Annotated FireBase Visual Guide, Feb 17, 2015)*

[Annotated FireBase Visual Guide, Oct 29, 2014](Annotated FireBase Visual Guide, Oct 29, 2014)

[Annotated FireBase Visual Guide, Oct 23, 2014](Annotated FireBase Visual Guide, Oct 23, 2014)

[Unannotated FireBase Visual Guide, Oct 29, 2014](Unannotated FireBase Visual Guide, Oct 29, 2014)


*most current


The Projects directory contains information on all projects in the FireBase.  To start, each project contains metrics and basic information about itself.  Each project also has a backlog of tasks yet to be completed, as well as a list of members assigned to the project.    Most notably, each project also contains a list of milestones (past and present) on the project.  Each milestone in turn contains metrics and basic information about itself, as well as a list of tasks within the milestone, each of which also contains metrics and information about itself.

The Users directory contains information about all of the users in the Firebase. In addition to some basic information about the user, (e.g. email address), each user has a projects subdirectory that contains both the ID and personal metrics for each of the projects that they are on. These metrics include the total hours and lines of code contributed and the percent of hours or lines of code that they contributed for that particular project. Under the project, there is also a milestones subdirectory (and tasks subdirectory under each milestone, with only tasks they are assigned to) with similar metrics for those milestones and tasks.

The Commits directory contains information about all of the commits in the Firebase. The commits are organized by project ID’s. The commits are identified by unique ID’s and contain information such as the user who committed it, a timestamp, metrics, the corresponding milestone/task, and a commit message.