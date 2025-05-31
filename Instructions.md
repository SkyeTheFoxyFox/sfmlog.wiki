A rundown of the syntax and behavior of each instruction.

## Import
`import file/path.sfmlib`

Executes the code contained in the file, usually this will contain macro and global variable definitions, but can technically contain anything. Standard practice is to use `.sfmlog` as the extension for normal code files, and `.sfmlib` for libraries.


## Block
`block outputVar @block-type x y rotation`

Places a block into the schematic, writing the link name to the output variable. if rotation is excluded it with point right, if the position is excluded it will be placed in a line just below y = 0.

## Proc
```
proc outputVar @proc-type x y
    #processor code
end
```

Places a processor into the schematic with the code contained within. If ran without arguments it will place a processor using the type defined in `$PROCESSOR_TYPE` (defaults to `@micro-processor`), in a square from (0,0).