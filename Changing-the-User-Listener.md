*Below are some basic instructions to get you started on making changes in 1_CommitListener.js*

### In the beginning...
- The opening lines handle connecting to a firebase and authorizing the script to make changes to it. 

### User Listener
#### Top-level listener
- This drills down through each user’s projects, milestones, and tasks (if they exist)
- It adds listeners for new ones along the way
- It then propagates task data up and calculates percentage contribution to lines of code and hours spent.

#### Want to propagate new data up to the milestone level?
- Add it to the “for each milestone” call and the milestone update call in aggregateUserProjectData

#### Want to propagate new data up to the project level?
- Add it to the list of “totalProject<field>” variables at the bottom of the “for each milestone” call, and add it to the project update call, in aggregateUserProjectData

#### Want to calculate new contribution data?
- Add the associated fields to the list in the project level of updateLocAndHoursContribs
