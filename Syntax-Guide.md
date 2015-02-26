This page describes the syntax of the _Fold_ programming language.

## Hello World

```lua
-- Here is a classical program which first implementation
-- dates to 1974, written by Brian Kernighan at Bell Labs.
-- This section is a comment it will be ignored by the compiler.

print "Hello, world!"
```

We could say that we can't learn much from this example, but in fact, it shows as some important invisible aspects of the language.  
The first one is that there are no special requirements for programs to start doing things. No namespace declaration and no _main_ function. Just a pretty nostalgic greeting.


## Literals

`...`

## Variable Bindings

Values may happily exist by themselves but for us it is more useful if we keep track of them by binding them to variables.

```lua
x = 42
str_1 = "This is a string"
```

## Functions

Functions are also values.