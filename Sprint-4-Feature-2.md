###Assigned features

**Displaying the deadline of projects**     
2 Story Points - [Trello Card] (https://trello.com/c/ZEc1uG9B/110-2-f2-user-story-4-1-3-as-a-user-i-want-to-see-the-time-deadline-of-the-project)     
**Sort projects alphabetically**      
2 Story Points - [Trello Card] (https://trello.com/c/lhtEfFTu/103-2-f2-user-story-2-2-3-as-a-user-i-want-to-be-able-to-sort-my-project-teams-alphabetically)     
**Viewing various lines of code(added and total, compared to others) charts**   
3 Story Points - [Trello Card] (https://trello.com/c/5g3jnFls/111-3-f2-user-story-4-2-1-as-a-user-i-want-to-be-able-to-see-my-total-lines-of-code-for-a-milestone)     
**Pulling lines of code added and deleted from git**   
3 Story Points - [Trello Card] (https://trello.com/c/k0ap66iv/168-3-f2-as-a-user-i-want-both-added-lines-of-code-and-removed-lines-of-code-to-be-extracted-from-my-local-repository-and-sent-to-he)
###Statuses

**Platform:** (someone from team please give a status)     
**Android:** Almost finished, some last minute bar chart label issues     
**iOS:** Sorting is complete, pie charts are complete, viewing due dates is complete. All done!    
**Web:** (someone from team please give a status)     
**QA:** (someone from team please give a status) 
##Overview
The goal of this feature is to get the metrics to display on the milestones and projects. The main metric in focus is the lines of code. The next goal is sorting capabilities and the ability to sort projects by name and due date. The final goal is to get due dates to display for projects and milestones.

## Android
![](https://trello-attachments.s3.amazonaws.com/54221683db3bee5d5cd6f15d/480x578/2ee05e13067df069dd31f4d16319aecf/DeleteMe.png)

For more details, check out our UI mockup [here](http://ninjamock.com/s/ibnhic)
## iOS
### Screenshot of Pie Graph
![Pie Chart, iOS](https://trello-attachments.s3.amazonaws.com/54221683db3bee5d5cd6f15d/750x1334/132597cfb5b98c019b8b7b5bdca2d330/iOS_Simulator_Screen_Shot_Nov_4%2C_2014%2C_11.15.15_PM.png)

### Screenshot of Sorting Capabilities
![iOS sorting capabilities](https://trello-attachments.s3.amazonaws.com/54221530bd5b63904a5ba915/750x1334/3935928d3ff6f1baad858dabf4c93fa8/iOS_Simulator_Screen_Shot_Nov_4%2C_2014%2C_11.18.11_PM.png)

## Platform
The mock data in the database was updated to reflect the correct format of lines of code and due date at each level of a project. The API was updated to reflect the proper schema for each of these. The Git Hook was updated to collect both added lines of code and removed lines of code from the developer's Git status.

The Trellos card detailing the work the user stories are here: [Trello](https://trello.com/c/k0ap66iv/168-3-f2-as-a-user-i-want-both-added-lines-of-code-and-removed-lines-of-code-to-be-extracted-from-my-local-repository-and-sent-to-he) [Trello](https://trello.com/c/ZEc1uG9B/110-2-f2-user-story-4-1-3-as-a-user-i-want-to-see-the-time-deadline-of-the-project)

The relevant Wiki pages to this feature are here:

###[Collecting lines of code from git commit](Git Commit Message Hook)

###[API for retrieving lines of code and due dates from database](API)

## Automated Testing Plan
* Go to different projects to make sure deadlines are displaying.
* Navigate different levels of the project to make sure lines of code are being displayed correctly
* Make sure multiple users can sort their projects alphabetically
