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

**Input:** The input to the conditions and the code block executed.

**Arguments:** A series of pairs of code blocks, with an optional default code case.

**Output:** The output of the code block's execution.

For each pair of code blocks, it executes the first code block. If that block returned a truthy value, it executes the second code block and halts. Else, it checks the next pair. A lone code block at the end is treated as the default case. This functions as a switch/case mechanism.

    100 | loop {
    	add 1 | case
    		{mod 3 | eq 0 | and [; mod 5 | eq 0]} {"FizzBuzz" | print}
    		{mod 3 | eq 0} {"Fizz" | print}
    		{mod 5 | eq 0} {"Buzz" | print}
    		{print}
    };

### call

**Input:** The input to the proc to be called.

**Argument 1:** A proc object (NOT proc name) to execute.

**Argument 2:** (optionally) A list of positional arguments to the proc.

**Argument 3:** (optionally) A map of flags to the proc. All keys must be strings.

**Output:** The output of the proc's execution.

This proc calls another proc, passing it the arguments and flags you provide it.

    3 | call $add [list 5] [map] | print ;

### try

**Input:** The input to the 'try' block.

**Argument 1:** The 'try' code block.

**Argument 2:** (optionally) The 'catch' code block.

**Output:** The output of the block's execution.

This proc executes the 'try' block, and if an error occurs, it stops execution of the block, and executes the 'catch' block, passing it the error message.

    3 | try { add [false] } { "OH NO, ERROR: $[]" | print } ;

### throw

**Input:** The error message.

**Output:** Nothing.

This proc throws a custom error. Useful in conjunction with `try`.

    "Hello, World" | throw ;

### repeat

**Input:** The input to the code block on each execution.

**Arguments:** zero or more variable definitions.

**Argument n:** The code block to execute.

**output:** The result of the last execution in the code block what was not created by `recur`.

This proc executes a code block repeatedly. If the code block returns a value created by `recur`, it halts. Else, it takes the values given and assigns them to the variables defined in the order they are defined, loopinng again. This is similar to Clojure's loop/recur structure.

    "BOOM!" | repeat [arg x 10] {
        if [$x | neq 0] {
            $x | print ;
            recur [$x | sub 1]
        }
    } | print ;

### recur

**Input:** Any value.

**Arguments:** zero or more values.

**output:** A structure suitable for use with `repeat`.

This command sets up the list of values to set the variables to in a `repeat` loop. See `repeat` for details.

    "BOOM!" | repeat [arg x 10] {
        if [$x | neq 0] {
            $x | print ;
            recur [$x | sub 1]
        }
    } | print ;

### while

**Input:** The value initially given to the 'while' block.

**Argument 1:** The 'while' code block.

**Argument 2:** The 'do' code block.

**Output:** The result of the last 'do' block.

This proc creates a conditional looping structure. It does the following steps:

1. Executes the 'while' block, giving it the result of the last 'do' block (or the input to this proc if it's the first time through).
2. Checks the returned value of the 'while' block. If it's the constant false, it breaks execution, returning the result of the last 'do' block (or the input to this proc if it's the first time through).
3. Executes the 'do' block, giving it the result of the last 'do' block (or the input to this proc if it's the first time through).
4. Repeats steps 1-4.

<pre>
    0 | while {le 10} {
        add 1 | print
    } | "Final Value: $[]" | print ;
</pre>

### loop

**Input:** The number of times to iterate.

**Argument 1:** The code block to execute.

**Output:** A list composed of the result of each execution in series.

This proc creates a ranged loop. It passes in a number between 0 and the input minus 1 for each execution of the block.

    100 | loop {
        print ;
    }

## Data Type Initialization
### proc

**Input:** Any value.

**Arguments:** An (optional) name, followed by arguments, followed by code. See below.

**Output:** The proc created.

This proc creates a proc, assigning it to the variable name given (if given). It takes a string, then zero or more argument definitions, and then a code block. When executed, the input to the code block is the input to the proc, and the variables are assigned as defined. The proc returned, when called, returns the output of the code block. See `arg` for details.

    proc test-proc [arg x] {
        "Got $x" | print ;
    } ;
    
    test-proc "Hello, World" ;

### arg

**Input:** Any value.

**Argument 1:** A name for the variable.

**Argument 2:** (optionally) A default value for the variable.

**Output:** The argument definition created.

This creates an argument structure, suitable for procs like `proc` and `let`. If no default value is specified, it is the constant false.

    proc test-proc [arg x "<nothing>"] {
        "Got $x" | print ;
    } ;
    
    test-proc ;
    test-proc "Hello, World" ;
    test-proc -x "Hello, World" ;

### flag

**Input:** Any value.

**Argument 1:** A name for the variable.

**Argument 2:** (optionally) A default value for the variable.

**Output:** The flag definition created.

This proc is like `arg`, but it creates a non-positional argument.

    proc test-proc [flag f] {
        "-f = $f" | print ;
    } ;
    
    test-proc ;
    test-proc -f "Hello, World" ;

### true, false

**Input:** Any value.

**Output:** The corresponding boolean constant.

This proc discards its input, and returns either true or false.

    true | if [] {"True is true."} {"UH OH"} | print ;

### list

**Input:** Any value.

**Arguments:** The values to put into the list.

**Output:** A new list.

This proc takes all of its arguments, and puts them into a new list, which it returns.

    list 1 2 3 & print ;

### map

**Input:** Any value.

**Arguments:** The keys to put into the map.

**Output:** A new map.

This proc takes all of its arguments, and puts them into a new map, which it returns. See `key` for details.

    map [key x 1] [key y 2] [key z 3] & "$[get-key]=$[get-value]" & print ;

### key

**Input:** Any value.

**Argument 1:** The key.

**Argument 2:** The value.

**Output:** A key definition suitable for use in `map`, `get-key`, etc.

This proc takes a key and a value, and turns it into a key pair.

    key k v | "$[get-key]=$[get-value]" | print ;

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