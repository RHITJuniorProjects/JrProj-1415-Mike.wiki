# Commits Table

The commits table is used to push edits into the projects table from the UI teams, as well as the commit interfaces developed by platform.

## Write rules
Anyone can write to the commits table as long as they pass the validation rules. Note: In future it might make sense to change this to anyone assigned to a project can commit to it.

## Validation rules
The only complex validation that takes place is that we validate that the project being written to actually exists in the project table. Otherwise it is only [generic type validation](Validation Rules) on the bottom level of the commit.