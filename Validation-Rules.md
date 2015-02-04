# Validation Rules
* Generic Type Validation
* Existence Validation
* Assignment Validation
## Generic Type Validation
Generic type validation is exactly what it sounds like. It takes place on leaf nodes of the firebase, ensuring that numbers are stored as numbers and strings are stored as strings. For example if you wanted to name your project "2". you could. However 2 would be stored as a string, not a number. Likewise you cannot write the string "23" into a metrics field, such as total_added_lines_of_code, as this field expects a number. Note that other basic validation, such as the number being positive, may also be performed in these.

Examples include:

* "total_hours":{  
 ".validate":"newData.isNumber() && newData.val() >= 0"
},
* "total_lines_of_code":{  
 ".validate":"newData.isNumber() && newData.val() >= 0"
},
* "category":{  
 ".validate":"newData.isString()
}
## Existence Validation
This type of validation takes a string and checks to see if this string is stored somewhere else in the firebase. The most common instance of this rule is to ensure that something, such as a projectId, is actually a valid ID, meaning that there does actually exist a project with the given ID. However they can be used for other things as well.

Examples include:

* "(root.child('default_categories').hasChild(newData.val()) || root.child('projects/' + $projectID + '/custom_categories').hasChild(newData.val()))"
* "$projectID":{
   ".validate":"root.child('projects').hasChild($projectID)",
}