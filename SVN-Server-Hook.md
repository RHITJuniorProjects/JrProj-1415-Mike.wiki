Per Mike's request, SVN support is not an interactive REPL like the Git hook. Instead, all of the data must be included in the commit message. This triggers an SVN hook that must be installed on the SVN repository server.

## Installing server hook
All of the files in Code/Platform/Svn/ServerHook need to be placed in `/..(path to svn repo)../hooks` on the SVN server. If the SVN server is running Windows, rename `pre-commit` to `pre-commit.bat`.

Note that __init__.py is intentionally empty. The presence of this file allows the hook to import the other files as libraries.

## Code Structure
#### pre-commit
This is a bash script that is invoked whenever someone attempts to commit to the repo. It pulls the commit message and the diff of the commit and passes them to the python hook.

#### firebase_utils
This file provides convenient helper methods for interacting with our database. This file is shared by several parts of the backend system, not just the svn hook.

#### svn_utils
This file is responsible for interacting with SVN. At the moment, it contains one method that parses the result of an SVN diff command to obtain the number of lines added and removed.

#### henry_svn_hook
This is where the actual code lies. It is responsible for parsing the commit message to extract the appropriate fields. It ensures that all the required fields are present and then writes them to the database. If some fields are missing, it raises an Exception that rejects the commit.


## Usage
I set up an SVN server for testing purposes on henry-node-server.csse.rose-hulman.edu. You can view the SVN repos in `/var/svn/repos`. At the time of writing, only one repository exists on the server `test_repo1`.

You can connect to `test_repo1` with the following URL:
```
svn+ssh://csse@henry-node-server.csse.rose-hulman.edu/var/svn/repos/test_repo1/
```

Note that in the above URL, the user is `csse`. The password is `platform`.

An example valid commit message showing all of the required fields is below.
```
SVN commit demo [hours:1] [project:Henry - Platform] [milestone:Sprint 9] [task:Refactor Windows Initializer] [status:Closed] [email:ajmichael0@gmail.com]
```