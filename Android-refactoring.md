## These are the specific elements that need improvement on the android app

Fix the logic and display of My Tasks and place the button on the home screen.

status: Completed

Remove My Tasks button from Milestone view.

status: Completed

Change text color on Project view slider button as users could not see text

status: removed from this sprint(decided we needed to change too much to be viable this sprint)

Bounties need to be the same type as iOS (need to communicate & use the same design)

status: Completed

User needs to be highlighted as iOS has in the leader board

status: completed

## Notes on Android Refactoring

* Follow Android Naming Conventions for private fields (mField) (Tyler thinks this is important)

* Take special notes of the Callbacks interfaces used in many of our UI classes

* No hardcoded Strings. Any hardcoded string should be moved to strings.xml or made a static variable (Depends on the context, strings displayed to user, yes)

* Firebase URLs should be stored in a single place and not be constructed using on the fly string concatenation. (Tyler thinks this is not important)

* Private inner classes for listeners should be removed or moved next to private methods where they're used. 

* Methods should be created for setting complex labels rather than String concatenation within the code. 

* Any commented out code should be removed

* UI setup in our UI classes should be broken up into smaller methods rather than being a giant block of code (Tyler thinks this is important)

* Remove ‘TODO Auto-generate Method Stub’ comments wherever they are found (Tyler thinks this is important)

* Many of our Firebase EventListeners have near idential onChildAdded and onChildChanged methods that require lots of string comparison

* Methods for getting chart data from an object should be cleaned up and possibly moved.

* Methods should not be ordered in a hodge podge way. Getters and setters, for instance, should all be together. (Tyler thinks this is important)