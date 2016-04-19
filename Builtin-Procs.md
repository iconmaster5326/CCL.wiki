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
### var
### let
### if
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

**Input:**

**Argument 1:**

**Output:**