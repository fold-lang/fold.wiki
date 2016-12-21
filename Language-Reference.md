
This document is the official reference for Fold programming language.

## Syntax Elements

The language is made of expressions and the main elements of the expressions are:

- _**Atoms**_ – simple values
- _**Forms**_ – compounds of atoms


## Core Syntax


The core syntax of Fold can be seen as a simplified Lisp.

```
expression =
  | atom
  | atom expression
  | '(' expression ')'

atom =
  | <bool>
  | <char>
  | <float>
  | <int>
  | <string>
  | <id>
  | <symbol>

```


## Forms

- Arithmetic Forms
- Binding Forms
- Lambda Forms


## Binding Terms

Binding forms are syntactic elements that give names to values.

```lua
x = 5
```

## Lambda Forms

```
x y -> x + y

sum : int -> int -> int
sum x y = x + y

```


## Collections


```lua
-- Tuples / Named Tuples (aka Records)
()
(1, "Hello")
(name: "Alan", age: 23)

-- Linked Lists
[]
[1, 2, 3, 4, 5]

-- Hash-maps
{"x": 89, "y": 32}

-- Arrays
([1, 2, 3, 4, 5] : Array Int)
```


## Definitions

- `=`, `let`, `where`

```julia
name = value

let name = value
    name = value
    ...
in
  expression
end

expression where
  name = value
  name = value
  ...
end
```

- `function`, `macro`

```julia
function name arg args...
  ...
end

macro name arg args...
  ...
end
```

- `module`, `interface`

```julia
module Name
  ...
end

module Name(Arg : M)
  ...
end

interface Name
  ...
end

interface Name (Arg :: M)
  ...
end
```

- `type`

```julia
type name = t1
type name = t1, t2, ...

type name = A
```
