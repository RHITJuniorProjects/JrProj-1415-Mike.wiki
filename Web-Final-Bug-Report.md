# Web Final Bug Report

*	Clicking the back button in the web browser will not take you to your last page, but rather to the home page. This is because the tasks, statistics, and leaderboard “pages” are all under the same URL as the projects. “…/projects”
*	If you go back to the homepage while logged in, the blue login button should probably exhibit the same functionality as the login/logout button in the top bar. You shouldn’t necessarily be able to login to a different account without logging out of the current account in my opinion.
*	If you are on the homepage, you can’t go to anything but the projects page (i.e. the My Tasks and My Statistics buttons don’t work).
*	Currently there is nothing populated in the My Statistics page. I don’t know if that’s just because the test6 account doesn’t have any or if there just isn’t anything implemented for it.
*	I don’t see the need for two different ways of switching between views (the sidebar and top bar).
*	The sidebar for view switching goes away for the My Tasks view.
*	You shouldn’t be able to view anything but the main page if you’re not logged in. There’s no need to view the projects or the leaderboard since you won’t have any projects or teammates if you aren’t logged in.
*	When popping up the login screen, it would be nice to have it autofocus on the email text bar.
*	When the window is too narrow, the bar will shift downward like so:
*	Gamification preferences do not persist after logging out and logging back on.
*	Gamification settings reset when the My Projects or Main Page button is clicked.

I was viewing the website in Chrome so I’m not sure if these are browser-specific issues or not.

Post Refactoring Sprint Report:
*       You can check your projects (or lack there of) when not logged in.
*       Gamification settings do not persist after logging out and logging back on.
*       Gamification settings reset when any page is refreshed.
*       In the project statistics graphs, the x-axis names overlap the key.
