This document is the developer's "application developer interface" for the Henry project. The data will be accessed via the thoroughly-documented and all-encompassing Firebase API which can be found [here](https://www.firebase.com/docs/). Information on the databases you will interact with can be found [here](Database). This document serves as a description of the data format within the database (which can be viewed directly [here: production](https://henry-production.firebaseio.com/), [here: staging](https://henry-staging.firebaseio.com/) or [here: test](https://henry-test.firebaseio.com/)).  A visual of the most current standard structure for the FireBase can be found [here](Visual FireBase Layout).


## Where you should write data
Metrics: Make a commit! The listener will then propagate the changes throughout the firebase.

Modifications to a project: (Examples: creating a new task, adding a member to the project, creating a new bounty) At the lowest level possible. For this information use the tables below.

Users: You can create a new user or change their name, email or trophies. All the "projects" stuff is metrics data, and so is read only.

## Top Level

Path|Fields|Substructures|Description|Status
---|---|---|---|---
/default_categories/ | None | category_name | Returns a list of default categories | Implemented
/trophies/ | None | cost, name, description, image | Returns a list of trophies. Not currently modifiable. If you wish to add a custom trophy, do it at the project level (custom_trophies). | Implemented
/users/ | None | simplelogin:ID | Returns a list of user IDs, under which is information about that user | Implemented
/users/simplelogin:ID | email, name| projects, commits | User specific information | Implemented
/users/trophies | None | trophyID | Returns a list of the user's trophies IDs | Implemented
/projects | None | projectID | Returns a list of projects, under which there is information about the project | Implemented 
/projects/projectID | added_lines_of_code, description, due_date, hours_percent, milestone_percent, milestones_completed, name, task_percent, tasks_completed, total_estimated_hours, total_hours, total_lines_of_code, total_milestones, total_tasks, removed_lines_of_code | backlog, commits, members, milestones | Project specific information, note that the milestones substructure contains a great deal more data | Implemented
/commits/ | None| ProjectID | Returns a list of all projectIDs that have been committed to | Implemented
/commits/projectID | None | CommitID | List of commits for selected project, each contains metrics information | Implemented
/commits/projectID/commitID | hours, lines_of_code, message, milestone, task, timestamp, task, user | None | Commit specific information | Implemented

## Substructures

Path|Fields|Substructures|Description|Status
---|---|---|---|---
/users/simplelogin:ID/projects | none| projectID| list of projects the user is on | Implemented
/users/simplelogin:ID/projects/projectID | added_lines_of_code, added_loc_percent, hours_percent, loc_percent, total_hours, total_lines_of_code, removed_lines_of_code, removed_loc_percent, role | milestones| information about the user's individual metrics for this project | Implemented
/users/simplelogin:ID/projects/projectID/milestones | none| milestoneID| list of milestones the user is on for this project | Implemented
/users/simplelogin:ID/projects/projectID/milestones/milestoneID | added_lines_of_code, added_loc_percent, hours_percent, loc_percent, total_hours, total_lines_of_code, removed_lines_of_code, removed_loc_percent | tasks | individual metrics for this milestone | Implemented
/users/simplelogin:ID/projects/projectID/milestones/milestoneID/tasks | none | taskID | list of tasks the user is assigned for this milestone/project | Implemented
/users/simplelogin:ID/projects/projectID/milestones/milestoneID/tasks/taskID | total_hours, total_lines_of_code | none| individual metrics for this task | Implemented
/projects/projectID/backlog | None | taskID | Contains all tasks not currently assigned to a milestone | Implemented
/projects/projectID/backlog/taskID|category, description, name|None| Returns tasks in the project's backlog | Implemented
/projects/projectID/commits|commitID|None| Returns a list of project commit IDs | Implemented
/projects/projectID/custom_categories/|None| category_name | Returns a list of custom categories | Implemented
/projects/projectID/custom_categories/category_name| True | None | The key of this field is the name of the custom category | Implemented
/projects/projectID/custom_trophies/|None|trophy_name|Returns a list of custom trophies. | Implemented
/projects/projectID/custom_trophies/trophy_name|name, description, image, cost|None|A collection information about the trophy. Note that image should be a URL.| Implemented
/projects/projectID/members|{simpleLogin:ID : role}|None | Returns a list of users on the project | Implemented
/projects/projectID/milestones | None | MilestoneID | List of Milestones by ID | Implemented
/projects/projectID/milestones/milestoneID | added_lines_of_code, description, due_date, estimated_hours, hours_percent, name, task_percent, tasks_completed, total_hours, total_lines_of_code, total_tasks, removed_lines_of_code | tasks | information about a milestone, as well as a list of tasks | Implemented
/projects/projectID/milestones/milestoneID/tasks | None | taskID | a list of tasks for the milestone | Implemented
/projects/projectID/milestones/milestoneID/tasks/taskID | added_lines_of_code, assignedTo, category, description, due_date, is_completed, name, original_time_estimate, percent_complete, status, total_hours, total_lines_of_code, removed_lines_of_code, updated_time_estimate | None | a collection of information about a specific task | Implemented
Page maintained by [Platform Team](Platform).