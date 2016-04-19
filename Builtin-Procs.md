This is a list of all of the procs currently implemented in CCL, as well as some ones that will be included in the future.

## Boolean Operations

### eq, neq, le, ge, lt, gt

**Input:** Object 1 to compare

**Argument 1:** Object 2 to compare

**Output:** A boolean value

This group of procs execute the corresponding comparison operation.

    3 | eq 5 | print ;
    10 | le 20 | print ;

### and, or

**Input:** Any value 1

**Argument 1:** Any value 2

**Output:** A boolean value

These procs execute their respective boolean relations.

    3 | eq 5 | and [10 | le 20] | print ;
    3 | eq 5 | or [10 | le 20] | print ;

### not

**Input:** Any value.

**Output:** A boolean value.

This proc performs boolean negation. It returns false is the input is truthy, and true otherwise.

(A value is _truthy_ if it is not the boolean value false.)

    1 | eq 2 | not | print ;

## Control Flow
### local

**Input:** The value to store.

**Argument 1:** The string of the variable name to store it in.

**Output:** The input.

This creates a local variable in the current scope with the name given.

    3 | local x ;
    $x | print ;

### var
**Input:** The value to store.

**Argument 1:** The string of the variable name to store it in.

**Output:** The input.

This assigns a value to an existing local variable in the closest scope. If no variable already exists, it works like `local`.

    5 | local x ;
    let { 3 | var x } ;
    $x | print ;

### let

**Input:** The input to the code block.

**Arguments:** The variables to create in the new scope.

**Argument n:** The code block to execute.

**Output:** The output of the code block's execution.

This takes in a list of variables and a single code block, and executes the code block, making those variables in that scope.

If it gets a string, it sets a variable with that name to this proc's input. If it gets an argument declaration (see `arg`), it sets the variable to the value given there.

    5 | let x [arg y 3] {
        print;
        $x | print;
        $y | print;
    }

### if

**Input:** The input to the condition and the code block executed.

**Argument 1:** The condition.

**Argument 2:** The 'then' code block.

**Argument 3:** (optionally) The 'else' code block.

**Output:** The output of the code block's execution.

This proc checks the first argument. If true, executes the first code block. If false, executes the other one (if provided).

    if [3 | eq 5] {"Everything is broken." | print} {"All operations normal." | print} ;

### case
### call
### try
### throw
### repeat, recur
### while
### loop
## Data Type Initialization
### proc
### arg
### flag
### true
### false
### list
### map
### key
## Input/Output
### print
### input
## Iteration and Transformation
### each
### pairs
### fold
### filter
### zip
## List/Map Operations
### get
### set
### has
### get-key
### get-value
### size
### empty
### append, append!
### prepend, prepend!
### find
### sort, sort!
### add, add!
### reverse, reverse!
## Mathematical Functions
### add, sub, mul, div, mod
### rand
## String Operations
### join
### split
### lower
### upper
### replace
### find
## Misc.
### pass
### echo
### type
### to-num
### copy