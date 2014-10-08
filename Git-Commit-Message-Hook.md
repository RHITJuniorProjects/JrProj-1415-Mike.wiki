## Git Hooks
Git hooks are a built-in feature of Git that very few people take advantage of (or are even aware of). When you call `git init` or `git clone`, a `.git` sub-directory is created inside of the Git Directory. Inside of this lives a `.git/hooks/` directory that contains all of the project's Git hooks. By default, there are no hooks. (There are hooks that end with `.sample` but these are not executed). Each hook is triggered by a different Git command and they can be triggered before or after the command executes. The hooks can be written in any language that can be treated as an executable. 

## Henry's Hook
Henry communicates with the [database](Database) through a `commit-msg` hook. This hook is a Python script that pulls information from the commit message and residual Git data, parses it and sends the results to Firebase. No calls to `henry` need to be made, it is all handled behind the scenes.

The commit message is expected to store meta-data regarding project milestones, hours worked, etc. An example Henry commit has the form:

`git commit -m "Added login functionality [hours:2] [milestone:1] [task:4]"`

If fields are not included defaults will be used. If Henry detects that a commit message has a formatting error, such as an unmatched bracket, it will prompt the user to cancel the commit but will give the user the option to proceed anyways if they so choose.

This code lives in [/Code/Platform/Hooks/](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/tree/master/Code/Platform/Hooks).

The Git hook needs to be added into each Git repository that the developer would like to connect to Henry. This process is automated by the [Henry Initialization Executable](Henry Initialization Executable).


Page Maintained by [Platform Team](Platform).