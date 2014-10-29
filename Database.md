# Locations
* Production: https://henry-production.firebaseio.com/ 
   * Write to this firebase once your code has been reviewed and tested by QA
* Staging:    https://henry-staging.firebaseio.com/
   * Write to this firebase once you have tested your code on the Test Server.
* Test:       https://henry-test.firebaseio.com/
   * Write to this firebase while you are writing and testing your code


If you do not have access to one of these databases, please contact michaea1@rose-hulman.edu as I most likely spelled your email address wrong.

# Structure
Refer to the databases for format questions. All changes will be first integrated into the test database and moved to production when they are confirmed. The class will be notified when this happens.

Also, we now have an [API](API) and [Visual FireBase Layout](Visual FireBase Layout).

#### User Log in/Authentication
Firebase stores a user’s username, password, and unique ID in a hidden to developers field for security [(more info here)](http://stackoverflow.com/a/14676121) Password encryption and security is handled by Firebase. When a user creates an account or logs in, a JSON object, auth, is return. Each time a new user is created, auth.uid **must** be written to /users/ with,at minimum, the structure 
uid{email:”email”}. This will allow us to identify which user is logged in.


Page maintained by [Platform Team](Platform).