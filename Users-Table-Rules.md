# Users Table
The users table is used to store metric data about the individual users.

## Write rules
Only the metrics server can write to the users table, EXCEPT in the creation of new data, or the editing of the users name or email.

## Validation rules
There is some [simple type validation](Validation Rules) done on the metrics, such as total_points, and some [formatting validation](Validation Rules) done on the top level, otherwise it is fairly loose. NOTE it might be good to increase the validation rules on this table.