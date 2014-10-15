###  [UI Mock](https://www.dropbox.com/sc/oe25h1ckfcw8a81/AACCSwv783IvJkqjjQ-K1OVda)


#### User Log in/Authentication
Firebase stores a user’s username, password, and unique ID in a hidden to developers field for security [(more info here)](http://stackoverflow.com/a/14676121) Password encryption and security is handled by Firebase. When a user creates an account or logs in, a JSON object, auth, is return. Each time a new user is created, auth.uid **must** be written to /users/ with,at minimum, the structure 
uid{email:”email”}. This will allow us to identify which user is logged in.
