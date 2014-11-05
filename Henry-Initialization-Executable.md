See [here](Installation Instructions) for installation instructions.

The Henry executable will behave similarly to the Git shell command.

To display the current version of Henry installed:

`henry version` or `henry -v` or `henry --version`


To view information on available Henry commands and proper formatting:

`henry help`


To connect an existing Git repository to an existing Henry project:

`henry init <projectname> <github username>`

This command will pull the latest [Git hook](Git Commit Message Hook) from a public-facing repository and place it in the .git/hooks/ sub-directory. If this location does not exist (because the command was not called from the root of an existing Git repository) then an error will be logged and no connection will be made.


![](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/blob/master/Documents/Platform/wiki_images/initializer.png)


At this time, there are no plans to support Henry project creation from the Henry command-line executable. Projects can only be created via the web interface.

The Henry executable is in the form of a Python script that needs to be added to a developer's path. Currently, this code lives in [/Code/Platform/Henry](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/tree/master/Code/Platform/Henry).

This executable will be placed in the developer's path by an installer.

Page maintained by [Platform Team](Platform).