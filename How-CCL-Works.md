CCL, at the surface, looks like a familiar shell scripting language. You run commands, give them arguments, and can pipe output to another command's input:

    echo "Hello, World!" | print ;

Commands in CCL are called **procs**.

If it's unambiguous that you're piping a constant and not a command, you can omit the `echo`:

    "Hello, World!" | print ;

Pipes can be chained:

    input | to-num | add 1 | mul 2 | print ;

Sub-expressions can be made with square brackets (NOT parenthesis). The first proc is piped the input of the outer expression, and the last proc pipes the output as the argument:

    “Hello ” | append [replace "H" "J" | lower] | print ; //prints "hello jello "

Variables, when created with procs such as `local`, can be accessed with dollar signs:

    "Hello" | local x;
    $x | print;

Optional arguments can be passed to procs with flags, which work like you expect:

    "a,b,c" | split //returns a list of every character
    "a,b,c" | split -sep “,” //returns a list containing "a", "b", and "c"

Some objects (such as lists and maps) are iterable in CCL. To do an operation on each element, use an ampersand:

    list 1 2 3 4 & [add 1 | print] ;

An ampersand operation returns a list consisting of the output of each iteration. This lets you chain them:

    list 1 2 3 4 & add 1 & print ;

The semicolon does something in CCL. When it separates two commands, the output of the first is discarded, and the input to the current block is piped in to the second:

    echo "Hello" ; print ; //prints "false"

Code is a data type in CCL. Curly brackets enclose blocks:

    "World" | let {
        "Hello" ; print ;
    } // prints "World"

CCL has both double and single quoted strings. Double-quoted strings let you use variable and expression substitutions in them:

    '5 times 5 is $[5 | mul 5]' | print ; // prints "5 times 5 is $[5 | mul 5]"
    "5 times 5 is $[5 | mul 5]" | print ; // prints "5 times 5 is 25"

In addition, you can omit quotes if you have a one-word string:

    echo Hello | print ; // prints "Hello"

