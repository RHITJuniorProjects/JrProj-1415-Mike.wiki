# Continue to improve the Metrics server.
Calculations Handled by the Metric Server

[Trello Card] (https://trello.com/c/uWAV3UH9/165-5-f4-metric-enhancements-platform-only)
* Finish the tasks in [in Sprint 3 Feature 16](https://github.com/RHITJuniorProjects/JrProj-1415-Mike/wiki/Metric%20Calculation%20Server)
* When a task is modified, the data updates in the Users Node, and the project's metrics and milestone's metrics update according
* When a task is created, necessary fields default to zero
* When a milestone is created, necessary fields default to zero
* When a project is created, necessary fields default to zero
* When a user is added to a project or task, the information in their user node reflects that.
* When a commit is made, the data from that commit is added to the task.

# Henry Initializer
Instead of manually adding hook files, the initializer pulls them from the Internet and puts them in the right locations
* The initializer supports the help command
* The initializer supports the version command
* The initializer supports the init command
* The initializer fails gracefully on exception

 [Detailed Initializer Specifications](Henry Initialization Executable)

# Testing Plan

The metrics test plan includes two levels.

        1. Test the metric server specifically for accuracy in calculations.  Start with a base skeleton JSON
        file, then patch that to the root so it makes a firebase that is predictable each time.  Then, add 
        various projects and tasks directly using the util procedures, and test to make sure the correct metric 
        values are showing up in all the correct places.  

        2. From this same framework, we can get a more holistic system test, including the commit hook, by 
        simulating a user commit from the command line rather than just injecting data into firebase manually.  
        To this end, we would have a script that automatically generates commits with known values through the 
        command line interface, to be sure that these are being stored in the correct format and are being 
        figured into the metrics correctly.  

Page maintained by [Platform Team](Platform).