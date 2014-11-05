This document serves as a high level description of the complete Henry system.

![System Architecture](http://i.imgur.com/2xtAcA7.png)

A brief description of the components and the connections follows.

1. [Henry initialization application](Henry Initialization Executable). This is an executable that will be installed and placed in the developer's PATH. For each git repository that the developer wants to connect to Henry, the developer will call the 'henry init' command from the root of the git repository. This will place a git hook in the .git/hooks sub-directory.

2. [Git hook](Git Commit Message Hook). Git hooks are an included functionality in all versions of git. They allow for the functionality of some of the common git commands to be extended. Henry's data collection mechanism takes the form of a commit-msg hook that runs whenever the 'git commit' command is executed. Git hooks can be any kind of executable file. In Henry, this file is a Python 2.7 script. To use Henry, developers may need to downgrade to Python 2.7.

3. [Database](Database). The data is stored in [Firebase](firebase.com). Firebase is a rapid-development, NoSQL database.

4. [Metric Calculation Server](Metric Calculation Server)

5. [API specifications](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/wiki/API)
These are the API specifications for the database.

6. [Story map](https://trello.com/b/PSPGNqET/story-map)

7. [Use cases](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/wiki/Use-cases)

8.  [Visual FireBase Layout](Visual FireBase Layout)

Page maintained by [Platform Team](Platform).