This document is the official reference for Fold programming language.

## Syntax Elements

The language is made of expressions and the main elements of the expressions are:

- _**Atoms**_ – simple values
- _**Terms**_ – compounds of atoms


## Terms

- Arithmetic Terms
- Binding Terms
- Lambda Terms


## Binding Terms

Binding terms are syntactic elements that give names to values.

```lua
x = 5
```

## Lambda Terms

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

