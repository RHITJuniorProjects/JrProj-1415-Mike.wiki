# Overview
Firebase security rules have two main components - validation rules and authentication rules. In order to successfully write to a location, you must pass both rules.

Validation rules ensure that the data written to that location is what is expected(type/value/length/etc)
The validation rules have the key of ".validate" and the value of the validation rule.

Authentication rules decide who is allowed to write to that location.

The Metric Server is validated with a [security token ] (https://www.firebase.com/docs/web/guide/login/custom.html) and is allowed to write anywhere

The firebase security rules are written as a JSON object, with several available javascript functions from [the Firebase security API](https://www.firebase.com/docs/security/api/)

The structure of the rule JSON object is as follows:

 "Field_Name":{    
 ".validate": "validation rule here",   
 ".write" : "write rule here",   
 "Any_Child_Node":{   
 ".validate": "validation rule here",  
 ".write" : "write rule here",  
      }  
}  
If you want to apply a rule to every child and those children have Unique IDS, you can define the name with a $. Once you define a name with a $, you can reference in rules written in its children.

"Field_Name":{  
 "$UniqueID":{  
 ".validate": "validation rule here",  
 ".write" : "write rule here",  
}  
}
