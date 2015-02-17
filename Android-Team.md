The **Android Team** is dedicated to developing the Android-side of the Henry Application for Android Phones and Tablets.

###Members
* L.E. Davey - daveyle@
* Ed Goldthorpe - goldthea@
* Adalyn Johnson - johnsoaa@
* Noah Miller - millerna@
* Tyler Rockwood - rockwotj@
* Austin Willis - willisaj@

###[Build Document](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/blob/master/Documents/Android/AndroidDeploymentDocumentation.pdf?raw=true)

###First Usability test(11/3/2014), 5 users
Generally went pretty well. Will link report when ready.
A couple of changes are clearly necessary.
* People were confused by the lack of labels. From now on, any data pulled from firebase will be labeled.
* People couldn't find the back button very fast, and some used the android back button, which closed the app. The new color scheme highlights the back button(contrasts).
Note: originally we planned to place a back arrow over the android logo, however the function necessary was only compatible with 4.3 and up, so the idea was scrapped.

### [Link to the ninjamock page] (http://ninjamock.com/s/ibnhic)
This is the User Interface mockup across all features in android.
#### [Sprint 5 feature 3 ninjamock](http://ninjamock.com/s/rxjens)
#### [Sprint 5 feature 1 ninjamock](http://ninjamock.com/s/nczomk)
#### [Sprint 5 feature 2 ninjamock](http://ninjamock.com/s/qtudix)

###[Screen Shot 1] (https://trello-attachments.s3.amazonaws.com/545a68b28dd60a4b802ed836/800x1280/b667207be296777def0ad13014661d9f/Screenshot_2014-11-05-12-55-35.png)<br> 
###[Screen Shot 2] (https://trello-attachments.s3.amazonaws.com/545a68b28dd60a4b802ed836/800x1280/eb12f543f36556c20f37cf1bab1c5a19/Screenshot_2014-11-05-12-56-10.png)<br>
###[Screen Shot 3] (https://trello-attachments.s3.amazonaws.com/545a68b28dd60a4b802ed836/800x1280/47f677567d7835e1365d3b1670d0b5b4/Screenshot_2014-11-05-12-56-16.png)<br>  
###[Screen Shot 4] (https://trello-attachments.s3.amazonaws.com/545a68b28dd60a4b802ed836/800x1280/b14e4c8f2ca289e40d234bd6b57e72a4/Screenshot_2014-11-05-12-55-51.png)<br>  
###[Screen Shot 5] (https://trello-attachments.s3.amazonaws.com/545a68b28dd60a4b802ed836/1280x800/d02a8b7094c3611356a3df7602f36795/Screenshot_2014-11-05-12-59-06.png)<br>  
  
###[System Sequence Diagram] (https://trello-attachments.s3.amazonaws.com/541048d67cf9091d1d71780d/5422164ad843f720eabc737b/9f0ced349b9fc3452949c6557e07121f/SystemSequenceDiagram.pdf) <br>
###[Preliminary Design] (https://trello-attachments.s3.amazonaws.com/541048d67cf9091d1d71780d/5422164ad843f720eabc737b/0f641db391614999514fc3effab0e9ab/Preliminary_Design.pdf)<br>
###[Component Team Meeting Memo] (https://trello-attachments.s3.amazonaws.com/541048d67cf9091d1d71780d/5422164ad843f720eabc737b/e52f6b05971d8ca3cf593cb353600106/MEMORANDUM-Component.pdf) <br>                                
###[Coding Standard] (https://trello-attachments.s3.amazonaws.com/52b06ac6863e4912040084f5/543adc7d8081dd633711b259/588b8cf1106f0a5391003121b25f05a5/Coding_Standard.pdf )<br>

### Known issues
This exists as a list of bugs/general issues, we cannot add issues directly to the github without e-mail spamming everybody in the class unnecessarily.

#### quick fixes

We currently pull dummy data for the burndown information.

Custom task status categories are untested, however are not likely going to work.

####long term issues

Currently there is no chart for lines of code total under projects. Waiting on platform decision on how we should calculate those values.

All charts are synchronous, we need to decide how to update them on every change.

