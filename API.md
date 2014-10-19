This document is the developer's "application developer interface" for the Henry project. The data will be accessed via the thoroughly-documented and all-encompassing Firebase API which can be found [here](https://www.firebase.com/docs/). Information on the databases you will interact with can be found [here](Database). This document serves as a description of the data format within the database (which can be viewed directly [here](https://henry-production.firebaseio.com/), [here](https://henry-staging.firebaseio.com/) or [here](https://henry-test.firebaseio.com/)).

## Top Level

Path|Fields|Substructures
---|---|---
/users/simplelogin:ID | email, name, github | projects, tasks
/projects/projectID | description, hours_percent, milestone_percent, task_percent, total_estimated_hours, total_hours, total_lines_of_code | backlog, commits, members, milestones
/commits/commitID|hours, lines_of_code, message, milestone, task, timestamp, task, simplelogin:ID, status|None

## Substructures

Path|Fields|Substructures
---|---|---
/users/simplelogin:ID/projects|{projectID : role}|None
/users/simplelogin:ID/tasks/taskID|assigned_date|commits
/projects/projectID/backlog/taskID|category, description, name|None
/projects/projectID/commits|commitID|None
/projects/projectID/members|{simpleLogin:ID : role}|None
/projects/projectID/milestones/milestoneID|description, estimated_hours, hours_percent, name, task_percent, total_hours, total_lines_of_code|tasks
Page maintained by [Platform Team](Platform).