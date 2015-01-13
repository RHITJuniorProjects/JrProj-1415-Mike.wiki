## Feature description
Create longitudinal line charts for each of the metrics, comparing a user's value for each milestone. (Ex: A line chart for a user's lines of code committed for each milestone).
## iOS

**Status:** complete
See trello for the screenshot

## Web

**Status:** complete

[Mock up](http://ninjamock.com/s/greoqv) 

## Android

[Mock up](http://ninjamock.com/s/lebphe) 
Add additional longitudinal graphs.

Android added two graphs: Total Lines of Code added by Milestone, and Accuracy of Estimates by Milestone.

Total Lines of code displays the total lines of code as the y-coordinate, and the milestone when sorted by date, gives the x-coordinate.


Accuracy of Estimates displays for each user for each milestone, the actual time taken - the estimated time / the estimated time. There will be multiple lines, one for each developer. The data is created by summing the actual time taken for all tasks in a milestone assigned to a user, subtracting the sum of the estimated time for all tasks in a milestone assigned to a user and dividing by the sum of the estimated time. This gives the y-coordinate on the graph, and the milestone when sorted by date, gives the x-coordinate.


##Automated Testing Plan
Make sure there is a longitudinal line chart for each metric recorded<br>
Make sure sure the values compare a user's value for each  milestone<br>
Test with more than one user on more than one project.<br>