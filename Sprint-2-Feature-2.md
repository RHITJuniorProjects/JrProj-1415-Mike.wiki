## Status: _Doing_

[Trello](https://trello.com/c/9IyqBlmj)

## Details

### Feature Mock
[Android](https://trello-attachments.s3.amazonaws.com/5422164ad843f720eabc737b/530x1010/d63036dd1794672b0625e438dd3f0b9c/Milestone_List_-_Android.png)<br> A detailed mock up of the vertical phone and tablet view of milestones. After a Project is selected, a user can navigate to a list of milestones. The user would be able to see a list of milestones under a title of the project's name. <br>
[iOS](https://trello-attachments.s3.amazonaws.com/5422164ad843f720eabc737b/382x752/d2e14ace5556840f972f7bbe66911115/Milestone_List_-_iOS.png)<br> The design for the iOS mock up is much like that of Android. The main difference is in the use of a back button in the iOS title bar. <br>
[Web](https://trello-attachments.s3.amazonaws.com/5422164ad843f720eabc737b/1024x768/93e623cf6e8550bb0e0400005dc8cb02/Milestone_List_-_Web.png)<br> The mock up for the Website design shows a generic page with a project name title centered up. Below that project name is a list of milestones with their respective page links. 
### [Domain Model](https://trello-attachments.s3.amazonaws.com/541048d67cf9091d1d71780d/5422164ad843f720eabc737b/ae122cca01bdbfb6c85fb982aca06a36/Milestone_Domain_Model.pdf)
### [ER Diagram](https://trello-attachments.s3.amazonaws.com/541048d67cf9091d1d71780d/5422164ad843f720eabc737b/3230573578629cb4c0ec10bc9ce2b666/ER_Milestone_Diagram.pdf)
### [Activity Diagram](https://trello-attachments.s3.amazonaws.com/541048d67cf9091d1d71780d/5422164ad843f720eabc737b/1a25a75f156b3c3822cb2bd873da4660/Activity Diagram (1).pdf)
### [Use-Cases](https://trello-attachments.s3.amazonaws.com/541048d67cf9091d1d71780d/5422164ad843f720eabc737b/1a25a75f156b3c3822cb2bd873da4660/Use Cases.pdf)
### Automated Test Scripts<br>
•	When project screen is displayed, make sure the return button is in the top left.<br>
•	Make sure there name of the project is displayed under the return button.<br>
•	Make sure the Milestones are in below the project name, appearing in numerical order<br>
&nbsp;&nbsp;&nbsp;&nbsp; o	    Separate check for each milestone<br>
•	Make sure there is an info button on the top right<br>

Skeleton Sikuli script:<br>
exists(return to "Projects" button in top left);<br>
exists(info button in top right);<br>
exists(large name of project on second line);<br>
exists(list of milestones for the project);<br>
<br>
Use Case 1:<br>
Name: View Project<br>
Description: User clicks on a milestone and a list of tasks for that milestone is displayed.<br>
Actors: Developer<br>
Pre-Conditions:<br>
•	Project team has been created<br>
•	User has an account<br>
•	User is assigned to team<br>
Post-Conditions:<br>
•	List of tasks is displayed<br>
Special Requirements: N/A<br>
Basic Flow:<br>
1.	List of milestones for a project is displayed<br>
2.	User clicks on a milestone<br>
3.	Milestone page is displayed<br>
4.	User clicks on “View Tasks” button<br>
5.	List of tasks for the milestones is displayed<br>
Alternate Flow: N/A
