The [Git hook](Git Commit Message Hook) that collects data from commit messages has a specific format. If some fields are not specified by this format, the user will be prompted to enter them manually.


Henry fields are entered into the commit message with square brackets. For example, the command

`git commit -m 'implemented login functionality [hours:2] [milestone:Milestone 4] [task:Login functionality] [status:Implementation]'`

will will send four fields to the database: hours, milestone, task and status. Several other fields are automatically sent with the commit. These include: username, projectID, timestamp, lines of code changed and the full commit message.

If any fields are not entered, the user will be prompted for them. When appropriate, a list of acceptable fields will be displayed. This is especially helpful for milestone and task names, as the developer may not remember the exact name of the task that they are working on.


An example commit session where no fields were specified in the commit message is shown below.

![](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/blob/master/Documents/Platform/wiki_images/prompt_example.png)

Page maintained by [Platform Team](Platform).