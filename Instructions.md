A rundown of the syntax and behavior of each instruction.

## Import
`import file/path.sfmlib`

Executes the code contained in the file, usually this will contain macro and global variable definitions, but can technically contain anything.


## Block
`block blockVar @block-type x y rotation`

Places a block into the schematic, writing the link name to the output variable. if rotation is excluded it with point right, if the position is excluded it will be placed in a line just below y = 0.

## Proc
```
proc processorVar @proc-type x y
    #processor code
end
```

Places a processor into the schematic with the code contained within. If ran without arguments it will place a processor using the type defined in `$PROCESSOR_TYPE` (defaults to `@micro-processor`), in a square from (0,0).

## Defmac
```
defmac MacroName arg1 arg2 arg3
    #macro code
end
```

Defines a macro.

## Mac
`mac MacroName arg1 arg2 arg3`

Calls a macro.

## Getmac
`getmac macroVar MacroName`

Wraps a macro into a variable. This can be useful for passing macros into macros, and storing into tables or lists for use later.

## Setmac
`setmac MacroName macroVar`

Unwraps a macro from a variable.

## Type
`type output input`

Returns the type of a variable as a string.

## Pset
`pset var value`

Writes a value to a variable.

## Pop
`pop operation output input1 input2`

Computes an operation on one or two numbers. This works mostly the same as `op` would normally, and is useful for precomputing values.

## Strop
`strop operation output input1 input2 input3`

Does a string operation.

Valid operations:
 - `cat`: Concatenate two strings.
 - `num`: Convert a number to a string.
 - `int`: Convert a number to a string, but removing any decimal component.
 - `substr`: Get a substring between input2 and input3

## Strlabel
`strlabel labelString`

Appends a label to the output named by the input. This can be used to make jump tables and stuff automatically.

## Strvar
`strvar scope outputVariable inputString`

Creates an identifier based on the input string, in the desired scope, and writes it to a variable. The valid values for scope are `local` (which defines it to be in the scope `strvar` is executed in), `global`, and `unscoped`. `unscoped` can be used to create dynamic references to links that don't exist yet.