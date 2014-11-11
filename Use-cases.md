Use Cases

Standard commit:
1. User works on task
2. User makes commit through Git Hook
3. Firebase updates metric information
4. UI teams read new metric information and display information to the user

Updating task status through UI:
1. User updates task status through UI
2. Firebase updates
3. Firebase automatically updates metric information

Creating a project:
1. User creates project through web, provides vital information
2. Project is created in projects table, metrics data stubbed in automatically.
3. Project is added to the user set as project manager.

Assigning members to a project:
1. User is assigned to project through UI
2. User is added to the members field under project in project table, along with their role
3. Project is assigned to user in users table

Assigning tasks to a user:
1. Task is assigned to a user through UI
2. Under projects, the task in question's field AssignedTo is set to this user. Metric data is modified as necessary.
3. Under users, the user in question has the project in question modified to include this task.
4. In the users table the metrics information is defaulted in/modified as necessary.
Page maintained by Platform