## Team Members
* [Donnie Waters](mailto:watersdr@rose-hulman.edu)
* [Zach Hull](mailto:hullzr@rose-hulman.edu)
* [Asher Morgan](mailto:morganac@rose-hulman.edu)
* [William Mader](mailto:maderwc@rose-hulman.edu)
* [Cort Pugh](mailto:pughck@rose-hulman.edu)
* [Jiaqi Liu](mailto:liuj1@rose-hulman.edu)

## Code Review Checklist
#### Structure
* Is the code well-structured, consistent in style, and consistently formatted?
* Are there any uncalled or unneeded procedures or any unreachable code?
* Are there any leftover stubs or test routines in the code?
* Can any code be replaced by calls to external reusable components or library functions?
* Are there any blocks of repeated code that could be condensed into a single procedure?
* Are symbolics used rather than “magic number” constants or string constants?
* Are any modules excessively complex and should be restructured or split into multiple routines?

#### Variables
* Are all variables properly defined with meaningful, consistent, and clear names?
* Do all assigned variables have proper type consistency or casting?
* Are there any redundant or unused variables?

#### Loops and Branches
* Are all loops, branches, and logic constructs complete, correct, and properly nested?
* Are the most common cases tested first in IF- -ELSEIF chains?
* Are all cases covered in an IF- -ELSEIF or CASE block, including ELSE or DEFAULT clauses?
* Are loop termination conditions obvious and invariably achievable?
* Are indexes or subscripts properly initialized, just prior to the loop?
* Can any statements that are enclosed within loops be placed outside the loops?
* Does the code in the loop avoid manipulating the index variable or using it upon exit from the loop?

#### Miscelaneous
* Is the code clearly and adequately documented with an easy-to-maintain commenting style?
* Are all comments consistent with the code?
* Does the code avoid comparing floating-point numbers for equality?

## Automated Testing Tool
[Sikuli](docs.sikuli.org) is the automated testing tool that we are using to write testing scripts.  It uses Python and has easy to use screenshot tools to let us easily select elements of a GUI, click buttons, type, or whatever else we need to do to test the GUI.