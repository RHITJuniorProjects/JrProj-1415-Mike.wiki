This document is the developer's "application developer interface" for the Henry project. The data will be accessed via the thoroughly-documented and all-encompassing Firebase API which can be found [here](https://www.firebase.com/docs/). Information on the databases you will interact with can be found [here](Database). This document serves as a description of the data format within the database (which can be viewed directly [here](https://henry-production.firebaseio.com/), [here](https://henry-staging.firebaseio.com/) or [here](https://henry-test.firebaseio.com/)).

## Top Level

Path|Fields|Substructures|Description|Status
---|---|---|---|---
/users/ | None | simplelogin:ID | Returns a list of user IDs | Implemented
/users/simplelogin:ID | email, name, github | projects | User specific information | Implemented
/users/simplelogin:ID/projects | TBD | TBD | Information about user by project | Not Implemented
/projects | None | projectID | Returns a list of projects | Implemented 
/projects/projectID | description, hours_percent, milestone_percent, task_percent, total_estimated_hours, total_hours, total_lines_of_code | backlog, commits, members, milestones | Project specific information | Implemented
/commits/ | None | commitID | Returns a list of commit IDs | Implemented
/commits/commitID|hours, lines_of_code, message, milestone, task, timestamp, task, simplelogin:ID, status|None| Commit specific information | Implemented

## Substructures

Path|Fields|Substructures|Description|Status
---|---|---|---|---
/users/simplelogin:ID/projects|{projectID : role}|None| Returns the IDs of projects the user is on | Implemented
/users/simplelogin:ID/tasks/taskID|assigned_date|commits| Returns the IDs of commits made by the user | Implemented
/projects/projectID/backlog/taskID|category, description, name|None| Returns tasks in the project's backlog | Implemented
/projects/projectID/commits|commitID|None| Returns a list of project commit IDs | Implemented
/projects/projectID/members|{simpleLogin:ID : role}|None | Returns a list of users on the project | Implemented
/projects/projectID/milestones/milestoneID|description, estimated_hours, hours_percent, name, task_percent, total_hours, total_lines_of_code|tasks| Returns a list of project milestones | Implemented
Page maintained by [Platform Team](Platform).