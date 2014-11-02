## Git Hooks
Git hooks are a built-in feature of Git that very few people take advantage of (or are even aware of). When you call `git init` or `git clone`, a `.git` sub-directory is created inside of the Git Directory. Inside of this lives a `.git/hooks/` directory that contains all of the project's Git hooks. By default, there are no hooks. (There are hooks that end with `.sample` but these are not executed). Each hook is triggered by a different Git command and they can be triggered before or after the command executes. The hooks can be written in any language that can be treated as an executable. 

## Henry's Hook
Henry communicates with the [database](Database) through a `commit-msg` hook. This hook is a Python script that pulls information from the commit message and residual Git data, parses it and sends the results to Firebase. No calls to `henry` need to be made, it is all handled behind the scenes.

### Information Retrieval
The hook collects several pieces of information on each commit:
* email - collected from git logs
* added lines of code - collected from git logs
* removed lines of code - collected from git logs
* timestamp - collected from host system
* project - set on Henry initialization
* milestone - user is prompted, defaults to last value if user does not enter
* task - user is prompted, defaults to last value if user does not enter
* status - user is prompted, defaults to last value if user does not enter
* hours - user is prompted and required to enter

The official format for Henry commit messages can be found [here](Commit Message Format).

This code lives in [/Code/Platform/Hooks/](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/tree/master/Code/Platform/Hooks).

The Git hook needs to be added into each Git repository that the developer would like to connect to Henry. This process is automated by the [Henry Initialization Executable](Henry Initialization Executable).

An example commit session where no fields were specified in the commit message is shown below.

![](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/blob/master/Documents/Platform/wiki_images/prompt_example.png)

Page Maintained by [Platform Team](Platform).