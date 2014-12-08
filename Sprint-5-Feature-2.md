# Task Flagging
## Description
A task that is assigned to the current logged in user and is for the milestone for which the task list is being viewed, should be flagged in some way to indicate to the user that this task needs to be completed.

Optionally, some sort of different mark should be used to indicate that a task that meets the above criteria has been completed.

Collectively, the UI teams decided that the following symbols will be used. 
### Incomplete Task
![Incomplete Task](https://github.com/opoloo/androidicons/blob/master/assets/red_light/hdpi/ic_action_flag.png)

### Complete Task
![Completed Task](https://github.com/opoloo/androidicons/blob/master/assets/green_light/hdpi/ic_action_achievement.png)

Both of these images are open source and distributed under a [Creative Commons Atrribute-ShareAlike License.](http://creativecommons.org/licenses/by-sa/4.0/).
These images come from a set called "Android Developer Icons" and created by [Opoloo](http://www.opoloo.com/).
These images are copyright Opoloo. They can be found [here.](https://github.com/opoloo/androidicons)


[Web Mock](http://ninjamock.com/s/ytcgox)

[Android Mock](http://ninjamock.com/s/qtudix)

### Automated Testing Plan
* Sign in to a user who has tasks assigned to them
* Navigate to a Milestone that has tasks which the user is assigned to
* Make sure all tasks assigned to the user are flagged
* Make sure all tasks the user isn't assigned to are not flagged
* Assign the user to a new task
* Make sure that new task is assigned to the user