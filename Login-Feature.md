###Assigned features

**F4 = prompt for login**     
2 Story Points - [Trello Card] (https://trello.com/c/bfEPcDvJ/97-2-f4-user-story-1-1-1-as-a-developer-or-team-manager-logging-in-for-the-first-time-i-want-a-prompt-to-log-in)     
**F5 = saving credentials**      
2 Story Points - [Trello Card] (https://trello.com/c/ogdwYPRX/153-2-f5-user-story-1-1-2-as-a-new-user-i-want-my-credentials-to-be-saved-after-i-log-in-the-first-time)     
**F6 = auto-login**   
2 Story Points - [Trello Card] (https://trello.com/c/Z6GKLaTK/154-2-f6-user-story-1-2-1-as-a-developer-or-team-manager-logging-in-i-want-to-be-logged-in-automatically-when-i-start-up-the-app)     
**F7 = log-out**   
1 Story Points - [Trello Card] (https://trello.com/c/P7zHigze/100-1-f7-user-story-1-2-2-as-a-developer-i-want-to-be-able-to-log-out)
###Statuses

**Platform:** Finished     
**Android:** Finished     
**iOS:** Finished     
**Web:** Finished     
**QA:** Finished     

###  [UI Mock](https://www.dropbox.com/sc/oe25h1ckfcw8a81/AACCSwv783IvJkqjjQ-K1OVda)


#### User Creation, Log in, and Authentication Backend
Firebase stores a user’s username, password, and unique ID in a hidden to developers field for security [(more info here)](http://stackoverflow.com/a/14676121) Password encryption and security is handled by Firebase. When a user logs in, a JSON object, auth, is return. Each time a new user is created, their auth.uid **must** be written to /users/ with,at minimum, the uid{email:”email”}. This will allow us to identify which user is logged in.

Currently, we are supporting email/password log in.
How to login for each platform is documented in the Firebase API. Use the following calls when trying to authenticate a user:

[Web](https://www.firebase.com/docs/web/api/firebase/authWithPassword.html)

[Android](https://www.firebase.com/docs/java-api/javadoc/com/firebase/client/Firebase.html#authWithPassword(java.lang.String, java.lang.String, com.firebase.client.Firebase.AuthResultHandler)) 

[iOS](https://www.firebase.com/docs/ios/api/#firebase_authUserpasswordwithCompletionBlock) 

When these are called, you will receive a JSON object, which I will refer to  as authData. Each authData has a authData.uid field. This unique id is visible in our /users/ node and is how you can get information about who just logged in.

### SSD - Web
![Successful Login](http://i58.tinypic.com/2ch50sj.png)
![Unsuccessful Login](http://i58.tinypic.com/9k9gk4.png)

### Automated Testing Plan
Login
* Enter in an email and password for a user that has already been registered
* Make sure that the log in was successful
* Click the logout interface
* Make sure the logout brought me back to start of app
* Make sure credentials were saved after logout
* Enter in a invalid email and invalid password
* Make sure that doesn't log in successfully

Registration
* Enter in an email and password that is not in the database.
* Make sure the login was successful (web interface shows the current user logged in on the header)
* Log out
* Make sure the logout was successful
* Log back in with the same credentials
* Make sure the login was successful
* Log out
* Make sure the logout was successful