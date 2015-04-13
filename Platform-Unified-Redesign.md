<b>Redesign Summary<b><br>
The redesign was intended to unify the internal design of three user-interface platforms as to make future development and code improvement easier.

# [Unified UML Diagram] (https://trello-attachments.s3.amazonaws.com/552b2fecff9f6a4e323776f7/1302x699/a328f9de224f3cc1488c523fde49b212/Unified_UML_Diagram.PNG)

## [Old Android UML Diagram](https://trello-attachments.s3.amazonaws.com/552b2fecff9f6a4e323776f7/1383x655/faf4eb0bd40d710d28d9894a6ddfddb4/Old_Android_UML_Diagram.PNG)
## [Old iOS UML Diagram]()
## [Old Web UML Diagram](https://trello-attachments.s3.amazonaws.com/541048d67cf9091d1d71780d/552b2fecff9f6a4e323776f7/7ce2d759f0313bca5679dc6f2dc39c9f/Old_Web_UML_Diagram.pdf)
## [Old Web Documentation](https://trello-attachments.s3.amazonaws.com/541048d67cf9091d1d71780d/552b2fecff9f6a4e323776f7/26705409b2fdf2f9a7b980a5c8200b4c/Web_Code_Structure_Redesign.pdf)
## [Platform UML Diagram](https://trello-attachments.s3.amazonaws.com/552b2fecff9f6a4e323776f7/520x600/a8cf8c60f43c5b7b0086a9076e924d22/HenryOverall.png)

### Design Change Examples
Android Example: Duplicated functionality was replaced with a ChangeNotifier
### [Android Old](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/blob/iOS-Sprint11/Code/Android/android-studio/app/src/main/java/rhit/jrProj/henry/ProfileActivity.java)
### [Android New](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/blob/1fde9c1b88a7c989212653174cb11edb3290f2fe/Code/Android/android-studio/app/src/main/java/rhit/jrProj/henry/ProfileActivity.java)
iOS Example: New classes such as the TaskModel.m class were added to separate functionality from the GUI
### [iOS Old](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/tree/master/Code/iOS/Henry/Henry/Classes)
### [iOS New](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/blob/iOS-Sprint11/Code/iOS/Henry/Henry/Classes/TaskModel.m)
Web Example: A 2000+ line class was shorted to a class with less than 500 lines and the relative functionality distributed to the respective classes
### [Web Old](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/blob/master/Code/Web/public/henry.js)
### [Web New](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/blob/Web/Code/Web/public/henry.js)