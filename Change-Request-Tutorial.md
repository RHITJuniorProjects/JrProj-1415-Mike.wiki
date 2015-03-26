### The Feature
Users should be able to adjust the number of hours remaining on a task from the command line using the `henry edithours` command.


### Background
Every command that begins with `henry` is handled by the "initializer". There are (at least) two versions of the initializer: Linux and Windows. The Linux version is fully compatible with Mac. The windows version is very similar, but is packaged differently.

### Feature implementation
We will implement the feature for the unix version first as it requires fewer steps to test. The code is located in `/Code/Platform/Initializer/Unix/`. This folder contains the following files:
* henry - The actual initializer
* firebase_utils.py - A collection of helpful functions to interact with the database
* git_utils.py - A collection of helpful functions to interact with git meta-data
* svn_utils.py - A collection of helpful functions to interact with svn meta-data
* \__init__.py - An empty file that signifies to the Python interpreter that the other Python files may be referenced as libraries

We will only concern ourselves with `henry` and `firebase_utils.py`.

### Parsing the command
There is likely a more elegant way to do this, but the logic to determine which command to execute is implemented with a sizable if-statement in the main method of `henry`. We will simply add a new branch for our new command.
```
if len(sys.argv) == 1:
...
elif sys.argv[1] in {'edit','edithours'}:
    editHours(ref)
...
```
Note that we are giving the users two options to access this command: `henry edit` and `henry edithours`. We will write the `editHours` function next. We pass it `ref` which is our database connection. Most methods pass around one copy of `ref` so as not to be wasteful and to avoid race conditions.

### Determining the userID
It is possible for many people to use the same computer to access Git (and therefore Henry) with. Therefore the userID cannot be stored by the initializer. Instead it is determined on each command based on the current git email and the database. Luckily, this code already exists in the git and firebase modules. All we need to include is the following two lines:
```
email = git_utils.getEmail()
userID = firebase_utils.getUserID(ref,email)
```


### Determining the connected project
Since the initializor knows nothing about the current repository, we will check the git commit hook to determine the projectID.

First we check if this is even a git repository:
```
if not git_utils.inGitRepo():
    print 'Henry repository not initialized'
    return
```
Next we check if Henry is initialized and if so extract the project id from the git hook.
```
elif os.path.isfile(os.getcwd()+'/.git/hooks/commit-msg'):
    with open (os.getcwd()+'/.git/hooks/henry/commit.py') as f:
        fullfile = f.read()
    try:
        pID = re.findall(r"projectID = '([-\w]+)'",fullfile)[0]
    except:
        print 'Henry repository not initialized or corrupted'
        return

```





### Handling I/O
Since the user likely does not know the name of the milestone and task that they are editing off the top of their head, we will prompt them with a list of milestones and tasks for the project that is connected to the henry repository.

#### Prompting for milestone
Next we want to get all of the milestones from that project and display them to the user. The firebase_utils module includes a function getActiveMilestones that is useful here. It returns a map from milestone ID to milestone name. We can iterate over this with iteritems which converts it to a series of tuples. We can zip that with a range of integers to get a nice indexing of our milestones to display to the users.
```
milestoneIDs = firebase_utils.getActiveMilestones(ref,None,pID)
for index,(mID,mName) in zip(range(len(milestoneIDs)),milestoneIDs.iteritems()):
    print ' - '+str(index)+'. '+mName
```
We then prompt for input. For the sake of a simplicity, we will force our user to enter the integer corresponding to the choice of milestone.
```
try:
    sys.stdout.write('Milestone: ')
    selection = int(raw_input())
    assert selection >= 0
    assert selection < len(milestoneIDs)
except:
    print 'Invalid entry, input should be an integer from the list'
    return
mID = list(milestoneIDs)[selection]
```
#### Prompting for task
This is more or less identical to the code to prompt for prompting for milestone
```
print 'Tasks:'
taskIDs = firebase_utils.getAssignedTasks(ref,uID,pID,mID)
if len(taskIDs) == 0:
    print 'No tasks assigned to you for this milestone'
    return None
for index,(tID,tName) in zip(range(len(taskIDs)),taskIDs.iteritems()):
    print ' - '+str(index)+'. '+tName
try:
    sys.stdout.write('Task: ')
    selection = int(raw_input())
    assert selection >= 0
    assert selection < len(taskIDs)
except:
    print 'Invalid entry, input should be an integer from the list'
    return None
tID = list(taskIDs)[selection]
```

### Retrieving remaining hours from the database
The firebase_utils helper module does not currently support reading remaining hours from the database. So we will write that method in the firebase_utils.py file. Firstly, we need to decide on the parameters. It needs a `ref` to access the database. Furthermore, it will need the `projectID`, `milestoneID` and `taskID`. By inspection of the database we see that the path to the updated_hour_estimate field is '/projects/'+pID+'/milestones/'+mID+'/tasks/'+tID so the function is:
```
def getCurrentHourEstimate(ref,pID,mID,tID):
    path = '/projects/'+pID+'/milestones/'+mID+'/tasks/'+tID
    return ref.get(path,None)['updated_hour_estimate']
```

### Prompting user for updated hour estimate
Using the method from above, we display to the user the current hour estimate and prompt for a new hour estimate.
```
current = firebase_utils.getCurrentHourEstimate(ref,pID,mID,tID)
print 'Current Hour Estimate: '+str(current)
sys.stdout.write('Updated Hour Estimate: ')
try:
    update = int(raw_input())
    assert update >= 0
except:
    print 'Invalid number of hours, must be positive number'
    return
```

### Writing updated hour estimate to the database
Following the platform API, we update the hour estimate by writing to the commit table with a specific format. We will create a new function in `firebase_utils.py` to accomplish this. Again we get the path from inspecting the database. We get the format from the all-class email thread that was sent out about this.
```
def setCurrentHourEstimate(ref,hours,uID,pID,mID,tID):
    path = '/commits/'+pID
    ref.post(path,{
        'added_lines_of_code':0,
        'hours':0,
        'message':'direct change to task from command line',
        'milestone':mID,
        'project':pID,
        'removed_lines_of_code':0,
        'task':tID,
        'timestamp':int(time.time()*1000),
        'updated_hour_estimate':hours,
        'user':uID
    })
```

### The results
Everything is now implemented in Linux. You can see the standard use case in the image below:

![](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/blob/master/Documents/Platform/wiki_images/henry_edit.png)

### Porting to Windows
Windows is a major pain. The code is much more rigid as several things seem to cause errors randomly, specifically in the firebase library. Anyways, this change is fairly straight forward. All of the code that was added to the Unix files is added to the files with one exception. Since the windows commit files are compiled to EXEs, we can no longer parse them with a regex to extract the project ID. Instead we need to extract it from the commit-msg bash script which is stored as plain text.

The commit-msg file looks like this:
```
#!/usr/bin/env bash
.git/hooks/henry/commit.exe $1 "-JYcg488tAYS5rJJT4Kh"
```

So to extract the ID, the `getProjectID` function is now:
```
def readProjectID():
    try:
        with open('.git/hooks/commit-msg','r') as f:
            return f.read().strip().split(' ')[-1][1:-1]
    except:
        return None
```

### Compiling to EXE
Now that we have functioning python code for Windows, we use the python library cx_Freeze to convert python and it's dependencies into an exe and some dlls with an interpreter bundled inside. This means that our users don't need to have any or the firebase libraries (or even python) installed. The following code is a fairly standard template to invoke cx_Freeze. It is stored as `setup.py`.
```
import sys
import requests
from cx_Freeze import setup, Executable

include_files = [ "cacert.pem" ]

build_exe_options = {"include_files":[(requests.certs.where(),'cacert.pem')]}

setup(  name = "henry",
        version = "0.1.5",
        description = "Super great windows support",
        options = { "build_exe": build_exe_options },
        executables = [Executable("henry.py")])
```

To use this setup file to compile `henry.py` to an exe, we use the command `python setup.py build`. This sends the output to `./build/exe.win32-2.7`. What is in that folder _is_ Henry. It is the program that will be installed on the end-user's computer.

### Packaging the EXE into the installer
Now that we have runnable code, we need a way to get it onto the end-users computer. They _could_ copy those 10 or so odd files into their Program Files directory and then set the environment variables themselves. But that's probably too complicated, our target audience is Rose freshmen after all. Instead we use the WiX tool chain to package the program into an installer

WiX requires a configuration. The Henry configuration file lives in /Code/Platform/Installer/WindowsMSI/Henry_Installer.wxs. **Take all of the files from the output of the previous step and put them into a folder with this .wxs file.** Now, assuming that you have WiX installed and have access to the WiX executables `candle.exe` and `light.exe`, you can use the following commands to package the installer:
```
candle.exe Henry_Installer.wxs
light.exe Henry_Installer.wixobj
```

In reality, it will probably look more like
```
/c/Program\ Files\ \(x86\)/WiX\ Toolset\ v3.9/bin/candle.exe Henry_Installer.wxs
/c/Program\ Files\ \(x86\)/WiX\ Toolset\ v3.9/bin/light.exe Henry_Installer.wixobj
```

The output will be a Windows Installer file, Henry_Installer.msi. Congrats! You're done!