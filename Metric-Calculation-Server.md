This document provides a brief description of Henry's metrics collection. 

[Trello](https://trello.com/c/x32Icige/127-8-f16-user-story-6-1-1-as-a-developer-i-want-to-be-able-to-see-all-of-my-personal-analytics-and-those-analytics-associated-with-)

## Basics
Henry utilizes two node.js scripts to collect and update metrics data when a commit is made.
The commit is expected to have the format defined [here](Commit Message Format).
The code for the Metrics server lives in [/Code/Platform/Metrics/](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/tree/master/Code/Platform/Metrics).

## Included in Metrics
**Acquired from commit:**
* lines of code in this commit (acquired from the underlying git commit)
* hours spent on this commit
* any update in estimated hours for the associated task
* any update in status for the associated task


**Updated for the user who made the commit in [user listener script](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/blob/master/Code/Platform/Metrics/2_UserListener.js)**
* total lines of code in the associated task, milestone, and project
* total added lines of code on the associated task, milestone, and project
* total removed lines of code on the associated task, milestone, and project
* total hours spent on the associated task, milestone, and project
* hours percent contribution on the milestone and project
* loc percent contribution on the milestone and project
* removed loc percent contribution on the milestone and project
* added loc percent contribution on the milestone and project
* hours percent on the milestone
* any points acquired for the (completed) task
* points acquired for the task, milestone, project, and user

**Updated for the project associated with the commit in [project listener script](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/blob/master/Code/Platform/Metrics/1_CommitListener.js)**
* total lines of code on the task, milestone, and project
* total removed lines of code on the task, milestone, and project
* total added lines of code on the task, milestone, and project
* total hours spent on the task, milestone, and project
* percent of estimated hours completed on the milestone and project
* updated estimated hours on the milestone and project
* changes in status on the task
* percent of completed tasks on the milestone
* percent of completed milestones on the project
* burndown data for any change in the project

Page maintained by [Platform Team](Platform).