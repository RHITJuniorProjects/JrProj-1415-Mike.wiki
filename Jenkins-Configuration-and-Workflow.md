#Jenkins Configuration Instructions and Setup:

Jenkins is a continuous integration tool used to automate regression tests to be ran however the user wants to configure.  It can even be used to build an app and run the apps unit tests whenever a change is pushed to a GitHub repository.  Here are the details for how we set up Jenkins to work with Henry for the Android and iOS applications.  Jenkins hasn't been configured for the web application as we have simply not been able to figure out how to get it working.

##Android:

Before we create a project we first have to add a few plugins to our configuration.  From your Jenkins dashboard go to “Manage Jenkins”

![](http://i.imgur.com/MSqvga8.png)

From there, select “Manage Plugins”

![](http://i.imgur.com/FzOCMh2.png)

Select “Available”

![](http://i.imgur.com/OXXFCt9.png)

Then you’re going to need to install the following plugins:
* Ant Plugin
* Credentials Plugin
* Git Client Plugin
* Git Plugin
* GitHub API Plugin
* JUnit Plugin

A few of these might not have been used but extra plugins won’t hurt!

Now that we have all of the plugins we can start to configure our Jenkins setup.  Go back to the Jenkins dashboard and select “Manage Jenkins” like you did before.  Then select “Configure System”

![](http://i.imgur.com/nZNqmvH.png)

Then configure the following sections as they appear in the pictures.

![](http://i.imgur.com/IsUqDb5.png)

The filepath may be different on your machine but it’s wherever you have your android-sdk folder stored.

![](http://i.imgur.com/KzbN8j6.png)

You shouldn’t need to enter anything there because Jenkins will just look in the folder specified by the previous section.

![](http://i.imgur.com/NtprhpK.png)


Again, the exact filepath may differ on your machine but it’s wherever you have the git executable installed.


The rest of the setup looks like this:

![](http://i.imgur.com/AWvyS3l.png)

There is probably going to be sections in the setup that I didn’t mention but its safe to leave those blank.

Now that we have Jenkins setup we can setup the specific item to build our app.

![](http://i.imgur.com/MSqvga8.png)

Select “New Item” then select “Freestyle project” from the options given and give your project a meaningful name.  Something along the lines of “Henry Android” would be perfect.

You’re then going to be taken to the configuration page for the item.  There’s several things we need to fill in here.

![](http://i.imgur.com/Auv8iEo.png)

The URL and branch would change to match the URL of your repo and the branch you want to build.

![](http://i.imgur.com/Khj0HxH.png)

The build schedule is very configurable and if you click on the blue question mark, there is instructions for how to configure it further.

Next we want to select “Add build step” and select “Execute Windows batch command” and “Invoke Ant”

![](http://i.imgur.com/R8GjIhW.png)

For the ant command you can fill it out how its seen in the picture.  However the batch command may need to be modified a little bit.  When we were working on this, our project.properties file was giving us problems and so we had to delete the file after it got pulled from GitHub and then update the project.  The “android” environment variable also wasn’t working for some reason on our VM so we had to put in the absolute path do it in order to run an android command.  So for your project, I would begin by leaving that batch command out and seeing if it runs and if it doesn’t you may want to try what is shown in the picture.

That’s it for the setup now we can click “Build Now” and watch the magic!

![](http://i.imgur.com/s3Wgkya.png)

If all goes well you’ll see something like this back at the dashboard.

![](http://i.imgur.com/Ky0weDd.png)

The blue circle means that the build passed.

That’s it for the Android set up.  Now on to the iOS.

##iOS:

iOS setup is going to be very similar to the android one with some small variations.  To begin with, like you did with android, we need to install some more plugins.  Get all of the Git/Github plugins that you did for android as well as the plugin called “Xcode Plugin”.

Once you have those, navigate to “Configure System” like you did for android. Then add your git path like above.

![](http://i.imgur.com/NtprhpK.png)

![](http://i.imgur.com/wsjDEk7.png)


Again, these paths may differ for your machine.  Now we can create a new item like we did before for android.  Again select “Freestyle Project” and give it a meaningful name.  You will then be taken to the configuration for the item.

![](http://i.imgur.com/Auv8iEo.png)

Connect your git repository like you did for android (I used the same screenshot, your branch obviously isn't going to be "android").  Then add a build step “Xcode” and specify the target of your project.

![](http://i.imgur.com/MfyUTU1.png)

Now your project is ready to build and if you click “Build Now” you should get a similar success message that you did for the android build.