This document describes the installation process for the Henry Initialization Executable, from here on referred to as Henry.

## Setup
Henry requires Python 2.7. To test if you have Python 2.7 installed and set as your primary Python version, open a terminal and enter

`python --version`

You should receive the following output

`python 2.7.x`

If you do not receive this as output, please download the correct version of Python for your operation system [here](https://www.python.org/download).

## Mac/Linux

`curl https://raw.githubusercontent.com/aj-michael/Henry/master/henry -o /usr/bin/henry`

Confirm that Henry was installed correctly with

`henry --version`

At the time of writing, the expected output is nothing because we have not yet implemented this.


## Windows
Preliminary Windows instructions (these are still a work in progress).

1. Make sure you have Python < 3.0. Make sure that Python 2.x is in your environment variables and is the only Python in your environment variables. Start > Edit the system environment variables > Environment Variables... > Select 'Path' > Edit

2. Install Pip

    2.1 Download [get-pip.py](https://raw.githubusercontent.com/pypa/pip/master/contrib/get-pip.py).

    2.2 Add the path to pip.exe (probably C:/Python27/Scripts) to system environment variables

3. Open windows command prompt

    3.1 pip install requests

    3.2 pip install python-firebase

![](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/blob/master/Documents/Platform/windows.jpg)

## Next Steps
Installing Henry does not sync your local git repositories with Henry. To do that, continue reading [here](Henry Initialization Executable).


***

Page maintained by [Platform Team](Platform).