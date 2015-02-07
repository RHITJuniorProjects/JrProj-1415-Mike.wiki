*Below are some basic instructions to get you started on making changes in 1_CommitListener.js*

### In the beginning...
- The opening lines handle connecting to a firebase and authorizing the script to make changes to it. 

### Commit Listener

#### Want to listen for something new coming from a commit? 
- Change the second top-level listener to zero out that field at the task level (if it’s numerical data that needs to be aggregated)
- Change calculateMetrics, the first chunk after the try/catch blocks
- Change addMilestoneListeners to propagate the data

#### Want to change what’s in a burndown data point?
- Change calculateMetrics, the next chunk (where it has a comment about burndown data)

### Project Listener

#### Want to set new default values for a task?
- Change setDefaults accordingly (if it’s null, set to default, then update)

#### Want to aggregate a new field to the milestone level? 
- Zero it out in the milestone update call in addMilestoneListeners
- Zero it out in the milestone update call in taskChanged
- Add it to the milestone update call in aggregateTaskData
- Add it to the user update call in aggregateTaskData, if necessary

#### Want to aggregate a new field to the project level?
- Zero it out in the project update call in taskChanged
- Add it to the project update call in aggregateMilestoneData

#### Want to propagate a field, but not aggregate it?
- Skip the “zero out” parts of the aggregation instructions, and proceed with those instructions otherwise.
