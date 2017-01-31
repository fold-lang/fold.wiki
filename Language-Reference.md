_**This document is work in progress!**_

This document is the official reference for Fold programming language.

- [1 Introduction](#introduction)
- [2 Comments](#comments)
- [3 Literals](#literals)
    - [3.1 Booleans](#booleans)
    - [3.2 Numbers](#numbers)
    - [3.3 Text](#text)
    - [3.4 Symbols](#symbols)
- [4 Expressions](#expressions)
    - [4.1 Arithmetic Operations](#arithmetic-operations)
    - [4.2 Blocks](#blocks)
    - [4.3 Function Application](#function-application)
- [5 Control Flow](#control-flow)
    - [5.1 Conditionals](#conditionals)
        - [5.2 If Expressions](#if-expressions)
        - [5.3 When Expressions](#when-expressions)
    - [5.2 Pattern-matching](#pattern-matching)
        - [5.2.1 Match Expressions](#match-expressions)
        - [5.2.2 Conditional Matching](#conditional-matching)
        - [5.2.3 Pattern Views](#pattern-views)
    - [5.3 Exceptions](#exceptions)
    - [5.4 Loops](#loops)
        - [5.4.1 While Loops](#while-loops)
        - [5.4.2 For Loops](#for-loops)
        - [5.4.3 Recursion](#recursion)
- [6 Bindings](#bindings)
    - [6.1 Definitions](#module-definitions)
    - [6.2 Let Expressions](#let-expressions)
    - [6.3 Where Expressions](#where-expressions)
    - [6.4 Multiple Bindings](#multiple-bindings)
    - [6.5 References](#references)
    - [6.6 Monadic Bindings](#monadic-bindings)
- [7 Types](#types)
    - [7.1 Primitive Types](#primitive-types)
    - [7.2 Tuples](#tuples)
    - [7.3 Records](#records)
    - [7.4 Anonymous Records](#anonymous-records)
    - [7.5 Parametric Types](#parametric-types)
    - [7.6 Union Types](#union-types)
    - [7.7 Abstract Data Types](#abstract-data-types)
- [8 Collections](#collections)
    - [8.1 Lists](#lists)
    - [8.2 Sets](#sets)
    - [8.3 Arrays](#arrays)
    - [8.4 Dicts](#dicts)
- [9 Functions](#functions)
    - [9.1 Anonymous Functions](#anonymous-functions)
    - [9.2 Function Definitions](#function-definitions)
    - [9.3 Named Arguments](#named-arguments)
    - [9.4 Custom Operators](#custom-operators)
- [10 Modules](#modules)
    - [10.1 Module Definitions](#module-definitions)
    - [10.2 Signatures](#signatures)
    - [10.3 Type Modules](#type-modules)
    - [10.4 Module Extensions](#module-extensions)
    - [10.5 Module Functions](#module-functions)
    - [10.6 Imports and Includes](#imports-and-includes)
- [11 Error Handling](#error-handling)
- [12 Metaprogramming](#metaprogramming)
    - [12.1 Meta Attributes](#meta-attributes)
    - [12.2 Static Introspection](#static-introspection)
    - [12.3 Macros](#macros)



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

```javascript
## Primitives

Boolean values and logical operators.

```haskell
-> True
:: Bool = True

-> False
:: Bool = False

-> True && not (True || False)
:: Bool = False
```

> Note: the lines that start with an arrow, `->`, are treated as the input of the interpreter, followed by the inferred type and the evaluated result.

Numeric values with diferent radixes are supported. Underscores in the numeric values can improve readability and are ignored by the compiler.

```haskell
-> 123456789
:: Int = 123456789

-> 100_000_000
:: Int = 100000000

-> 0b0101010
:: Int = 42

-> 0xBADC0DE
:: Int = 195936478

-> 0o377
:: Int = 255

-> 3.1415926
:: Float = 3.1415926

-> 10.0 * 2 - 10.0 / 2
:: Float = 15.0
```

Strings and characters and multi-line strings.

```haskell
-> 'a'
:: Char = 'a'

-> "hello"
:: String = "hello"

-> """
   Multi-line strings can span multiple lines and
   don't require escapes for "quotation marks"
   """
:: String = "Multi-line strings can span multiple lines and\ndon't require escapes for \"quotation marks\""
```

Unit – a special value that is used for expressions with no value.
Unit has its own type `()` and only one value `()`. Mainly used as
a return type for effectful functions with no return value.

> Note: Unit values are always omitted from the interpreter's output.

```haskell
-> ()
```

Regular expressions. The interpreter shows examples of matched strings.

```haskell
-> /^[a-z0-9_.+-]+@[a-z0-9-]+\.[a-z]+$/
:: Regex = /^[a-z0-9_.+-]+@[a-z0-9-]+\.[a-z]+$/
-- Examples:
--   - "a@b.c"
--   - "r87.a9w_a+9@ak8-w.aoyz"
```

```haskell
-- Bindings can be used to name values.
-> a = 42
a :: Int = 42

-- Use blocks to group multiple expressions.
-> do
     a = 2
     b = 2
     a + b
   end
:: Int = 4

-- Binding blocks introduce variables in a delimited scope.
-> let
     a = 2
     b = 2
   in
     a + b
   end
:: Int = 4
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
