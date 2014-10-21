This document is the developer's "application developer interface" for the Henry project. The data will be accessed via the thoroughly-documented and all-encompassing Firebase API which can be found [here](https://www.firebase.com/docs/). Information on the databases you will interact with can be found [here](Database). This document serves as a description of the data format within the database (which can be viewed directly [here](https://henry-production.firebaseio.com/), [here](https://henry-staging.firebaseio.com/) or [here](https://henry-test.firebaseio.com/)).

## Top Level

Path|Fields|Substructures|Description|Status
---|---|---|---|---
/users/ | None | simplelogin:ID | Returns a list of user IDs | Implemented
/users/simplelogin:ID | email, name, github | projects | User specific information | Implemented
/users/simplelogin:ID/projects | TBD | TBD | Information about user by project | Not Implemented
/projects | None | projectID | Returns a list of projects | Implemented 
/projects/projectID | description, due_date, hours_percent, milestone_percent, name, task_percent, total_estimated_hours, total_hours, total_lines_of_code | backlog, commits, members, milestones | Project specific information | Implemented
/projects/projectID/backlog | None | TaskID | Contains all tasks not currently assigned to a milestone | Implemented
/projects/projectID/backlog/TaskID | category, description, name | Task specific information | Implemented
/projects/projectID/commits | commitID | None| information about the commits for this project. Used for internal metrics. | Implemented
/projects/projectID/members | role (stored under their UserID) | None | Contains information about the members on that team and their roles | Implemented
/projects/projectID/milestones | None | MilestoneID | List of Milestones by ID | Implemented
/projects/projectID/milestones/MilestoneID | description, due_date, estimated_hours, hours_percent, name, task_percent, total_hours, total_lines_of_code | tasks | information about a milestone, as well as a list of tasks | Implemented
/projects/projectID/milestones/MilestoneID/tasks | None | taskID | a list of tasks for the milestone | Implemented
/projects/projectID/milestones/MilestoneID/tasks/taskID | assignedTo, category, description, is_completed, name, original_time_estimate, percent_complete, status, total_hours, total_lines_of_code, updated_time_estimate | None | a collection of information about a specific task | Implemented
/commits/ | None| ProjectID | Returns a list of all projectIDs that have been committed to | Implemented
/commits/ProjectID | None | CommitID | List of commits for selected project | Implemented
/commits/ProjectID/CommitID | hours, lines_of_code, message, milestone, task, timestamp, task, user | None | Commit specific information | Implememented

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