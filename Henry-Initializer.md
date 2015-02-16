### Overview
The Henry initializer is the actual program that the user installs on their local machine. Note that this is not required to use Henry with SVN. At this time it is only needed for Git, however it could be expanded in the future. The initializer is designed to be used from a command line. Currently it supports Debian based terminals as well as GitBash and Cygwin.

### Commands
The initializer supports several commands.
* `henry version` - Displays the version number of the installed Henry installation
* `henry help` - Displays a list of supported commands as well as a basic usage example
* `henry init` - Connects an existing Git repository to Henry (described in detail later)
* `henry status` - Displays information regarding whether the current repository is connected to Henry
* `henry edithours` - Displays an interactive menu allowing users to change the expected hours remaining on tasks

### `henry init`
This command is really the whole point of the initializer. Since a user may not want every Git repository to be connected to Henry, we cannot set up Henry on Git initialization. And since Henry may be installed before the Git repository is created, we cannot set up Henry at the time that Henry is installed. So instead we leave this responsibility to the user through this command, `henry init`.

This command downloads the Git commit hook from our class's GitHub repository. It modifies the files it downloads to include the projectID and then it saves them in the .git/hooks subdirectory of the Git repository. This command may cause a noticeable delay on Windows systems with poor internet connection because the Windows commit hook is much larger (it is compiled into an EXE and DLLs).


#### Detecting User
The `henry init` command only allows a user to connect a repository to a project of which they are a member. But you may have noticed that the initializer does not prompt the user to enter their email address. This information is extracted from Git via a subprocess within the initializer. Specifically, it executes the command `git config --global user.email`.


### Implementation
The Henry initializer is a Python program that relies on a third party Firebase REST api wrapper. On Unix systems it is very easy to install the necessary dependencies. We have provided install scripts that do so. On Windows, however, it is much more complicated and fairly error prone. So instead we freeze the Python file as a Windows executable. Instructions for that are detailed [here](Freezing as EXE for Windows).


More details can be found [here](Henry Initialization Executable).