This document provides a brief description of Henry's metrics collection. 

[Trello](https://trello.com/c/x32Icige/127-8-f16-user-story-6-1-1-as-a-developer-i-want-to-be-able-to-see-all-of-my-personal-analytics-and-those-analytics-associated-with-)

## Basics
Henry utilizes a node.js script to collect and update metrics data when a commit is made.
The commit is expected to have the format defined [here](Commit Message Format).
The code for the Metrics server lives in [/Code/Platform/Metrics/](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/tree/master/Code/Platform/Metrics).

## Included in Metrics
**Acquired from commit:**
* lines of code in this commit (acquired from the underlying git commit)
* hours spent on this commit
* any update in estimated hours for the respective task
* any update in status for the respective task


**Updated for the user who made the commit**
* total lines of code in the associated project
* total lines of code in the associated milestone
* total added lines of code on the project
* total added lines of code on the associated milestone
* total removed lines of code on the project
* total removed lines of code on the associated milestone
* total hours spent on the associated project
* total hours spent on the associated milestone
* hours percent on the project
* loc percent on the project
* removed loc percent on the project
* addded loc percent on the project
* hours percent on the milestone
* loc percent on the milestone
* removed loc percent on the milestone
* addded loc percent on the milestone
* added loc for the task
* removed loc for the task
* loc for the task
* hours for the task
* any points acquired for the (completed) task
* points acquired for the milestone
* points acquired for the project
* points acquired for the user across all projects

**Updated for the project associated with the commit**
* total lines of code on the project
* total lines of code on the associated milestone
* total removed lines of code on the project
* total removed lines of code on the associated milestone
* total added lines of code on the project
* total added lines of code on the associated milestone
* total hours spent on the project
* total hours spent on the milestone
* percent of estimated hours completed on the project
* percent of estimated hours completed on the milestone
* updated estimated hours on the milestone
* updated estimated hours on the project
* changes in status on the task
* percent of completed tasks on the milestone
* percent of completed milestones on the project

Page maintained by [Platform Team](Platform).