# Validation Rules

Validation is the process of ensuring that the data is clean and valid. Types of it include:

* Generic Type Validation
* Advanced Type Validation
* Existence Validation
* Formatting Validation
* Assignment Validation

## Generic Type Validation
Generic type validation is exactly what it sounds like. It takes place on leaf nodes of the firebase, ensuring that numbers are stored as numbers and strings are stored as strings. For example if you wanted to name your project "2". you could. However 2 would be stored as a string, not a number. Likewise you cannot write the string "23" into a metrics field, such as total_added_lines_of_code, as this field expects a number. Note that other basic validation, such as the number being positive, may also be performed in these.

Examples include:

* "total_hours":{  
 ".validate":"newData.isNumber() && newData.val() >= 0"
}
* "total_lines_of_code":{  
 ".validate":"newData.isNumber() && newData.val() >= 0"
}
* "category":{  
 ".validate":"newData.isString()
}

## Advanced Type Validation
This type of validation takes validation a step further, and ensures that data follows a specific format or is found in a hard coded list.

Examples include:

*"due_date":{".validate":"newData.isString() && (newData.val().matches(/No Due Date/) || newData.val().matches(/^(19|20)[0-9][0-9][ -\\/. ] + (0[1-9]|1[012]) [ -\\/. ] + (0[1-9]|[12][0-9]|3[01])$/))"
}
*"$loginId":{ ".validate":"newData.isString() && newData.val().matches(/Lead|Developer|Client|QA|Other/)"}

## Existence Validation
This type of validation takes a string and checks to see if this string is stored somewhere else in the firebase. The most common instance of this rule is to ensure that something, such as a projectId, is actually a valid ID, meaning that there does actually exist a project with the given ID. However they can be used for other things as well.

Examples include:

* "(root.child('default_categories').hasChild(newData.val()) || root.child('projects/' + $projectID + '/custom_categories').hasChild(newData.val()))"
* "$projectID":{
   ".validate":"root.child('projects').hasChild($projectID)",
}

## Formatting Validation
This type of validation is used to ensure that all required fields exist and are populated correctly if only certain values are acceptable.

Examples include:

* "$projectID":{ ".validate":"newData.hasChildren(['name','due_date','description','members']) || data.hasChildren(['name','due_date','description','members'])}
*"$taskID":{ ".validate":"newData.hasChildren(['category','description','name'])"}

##Assignment Validation
This type of validation is actually a [write rule](Write Rules) which will only grant you writing privileges if you are assigned to the thing you are trying to write to.