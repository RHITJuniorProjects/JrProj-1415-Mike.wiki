# Locations
* Production: https://henry-production.firebaseio.com/ 
* Staging:    https://henry-staging.firebaseio.com/
* Test:       https://henry-test.firebaseio.com/

If you do not have access to one of these databases, please contact michaea1@rose-hulman.edu as I most likely spelled your email address wrong.

# Structure
Under construction. In the mean-time, examine any of the databases listed above to see the structure.
#### User Log in/Authentication
Firebase stores a user’s username, password, and unique ID in a hidden to developers field for security [(more info here)](http://stackoverflow.com/a/14676121) Password encryption and security is handled by Firebase. When a user creates an account or logs in, a JSON object, auth, is return. Each time a new user is created, auth.uid **must** be written to /users/ with the at minimum the structure 
Uid{email:”email”,name:”name”}. This will allow us to identify which user is logged in.


Page maintained by [Platform Team](Platform).