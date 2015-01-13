##Description
Creating a burn-down chart viewable for each milestone. Mike communicated with us a chart that we were not prepared for. We decided to implement a very basic burndown chart for this sprint, and deal with what Mike wanted later.

##Mockups
We are assuming that the burn down chart will be placed within the already existing drop down menu for analytics, so the only mock we need is how the chart will look, provided below.
http://i1380.photobucket.com/albums/ah191/Edward_Alexander_Goldthorpe/New_zps8859af56.jpg

##Android
**Status:** Still needs to pull data.

The burn down chart is there.


##iOS
**Status:** ???
The burn down chart appears in the milestone detail view once you select burn down on the graph selector.
The current data is not the best but it is properly getting firebase data.
 
##Web

**Status:** complete

The burn down charts appear below the list of tasks for each milestone once it is selected, with the date timestamp as x-axis and hours as y-axis.

##Automated Testing Plan
Make sure a burn-down chart is present<br>
Make sure the contents accurately reflect whats on the database<br>
Test with more than one project and user<br>