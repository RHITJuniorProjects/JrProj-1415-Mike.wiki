QA Android Bug Report
<br>Font Overlap:
<br>1.	Login(test2@test.com  ->  test)
<br>2.	Select Henry-Platform
<br>3.	Lines of Code for Adam coming out of graph overlaps “Lines Added For Henry Platform”
<br>a.	Same for LoC for milestones

<br>Authentication Abort:
<br>1.	Attempted to log in with ;lkad@aim.com -> asdk
<br>2.	Immediately after, I attempted to sign in with my username and password and received “FirebaseError: Due to                     <br>1. another authentication attempt, this authentication attempt was aborted before it could complete.”
<br> a.	Entering a bad username and password and then entering a a legit one causes this error

Android is the only team checking for password long than 4 character(Many users created for testing have test as password)