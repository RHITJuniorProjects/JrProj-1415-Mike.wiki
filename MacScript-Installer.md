Due to lack of motivation to learn how to write packages for an actual Mac package manager, the mac installer is just a shell script. It is located at `/Code/Platform/Installer/Mac/install_henry_mac.sh`. It installs henry in `/usr/bin/lib/henry` and creates a symlink to `/usr/bin/henry`.

Run it as `sudo ./install_henry_mac.sh`.

### Components
These are all of the components it installs.
* python2.7 - Necessary to run installer and commit hook. Python 3+ will not work. Behavior with other versions of python is unknown.
* pip - Python package manager to install necessary modules
* requests - Python module for accessing REST api. I don't know why this isn't in the standard libraries.
* python-firebase - Third party python wrapper for Firebase REST api. Contains several bugs and overall is not very good.
* henry - This is the initializer. Downloaded from the class Github repo.
* __init__.py - Empty file, necessary for accessing other python files as libraries.
* firebase_utils.py - contains some helper methods specific to our database.
* git_utils.py - contains helper methods for extracting meta-data from git commits
* svn_utils.py - contains helper methods for extracting meta-data from svn commits

If there's interest in the future, this could definitely be done as a Homebrew package.

Unfortunately, the Macs in the CS lab don't have root access, so this script won't work there.