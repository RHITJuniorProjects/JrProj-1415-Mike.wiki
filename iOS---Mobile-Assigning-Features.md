# Feature 13 - Assigning tasks to other developers
A project manager on the mobile device will have the ability to assign a task to another developer. When the user has entered the task description view page, there will be a button titled "Set developer for this task" that will take the user to a new list view that contains all of the developers available for the project. At this point in time, only one developer is allowed to be assigned to a task. 


# Feature 14 - Assigning teams to features
Because this was listed as a "non-mobile" feature, assigning teams to features is **NOT** available in the mobile app and will not be unless there is a change in policy from our client.

# Feature 15 - Self-assigning a task as a developer
If the user is NOT a project manager, but rather a developer, they will still have the ability to assign themselves as responsible for a task. At the time of this writing (10/20/14), this feature is not implemented because project manager status is currently not implemented in the database. 

# Feature 17 - Viewing the description of a task
Pretty self-explanatory. This was done in the same way that Projects, Milestones, and Tasks were done by querying the Firebase database and displaying the description field.