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
