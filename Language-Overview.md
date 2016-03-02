A quick overview of _Fold_ for the impatient. This document only covers the basics of the syntax and describes some fundamental language constructs. By providing many practical examples its goal is to demonstrate how the language feels and works and not to be a formal description.

For a step-by-step introduction to the language read the [[Language Guide]] or if you are looking for a detailed specification consult the [[Language Reference]].

## Comments

```haskell
-- Line comments start with a double dash.

---
Block comments that start with a triple dash and can span
multiple lines.
---
```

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

--
-- Collections
--

-- Lists
-> [1, 2, 3, 4, 5]
:: List Int = [1, 2, 3, 4, 5]

-- Sets
-> {1, 2, 3, 4, 5, 4, 2}
:: Set Int = {1, 2, 3, 4, 5}

-- Vectors
-> Vec [1, 2, 3, 4, 5]
:: Vec Int = Vec [1, 2, 3, 4, 5]

-- Ranges
-> 0 .. 9
:: Range Int = 0 .. 9

-- Ranges also work with dates and other types.
-> Date "2016-01-01" .. Date "2016-01-31"
:: Range Date = 2016-01-01 .. 2016-01-31

-- Ranges up to a limit (excluding the limit) can be created with the `^` operator.
-> a = ^ 4
a :: Range Int = 0 .. 3

-- Lists can be created with ranges.
-> List (1 .. 5)
:: List Int = [1, 2, 3, 4, 5]

-- Get the first, the nth and the last element of the list.
-> List.first a    -- May return None if the list is empty.
:: Int? = Some 0
-> a # 3           -- Equivalent to `List.nth a`
:: Int? = Some 3
-> a # -1          -- Equivalent to `List.last a`
:: Int? = Some 4

-- Finding elements and indices.
-> 2 in? a
:: Bool = True

-- The `in` operator can also be used to test a list of elements.
-- For every element in `^5`, tell if it exists in `[0, 3, 4]`.
-> ^5 in [0, 3, 4]
:: [Bool] = [True, False, False, True, True]

-- Create pairs by zipping two lists.
-> zip (^5) (^5 in [0, 3, 4])
:: List (Int, Bool) =
     [(0, True),
      (1, False),
      (2, False),
      (3, True),
      (4, True)]

-- Lists support pattern matching.
-> head & tail = 1 .. 5
head :: Int = 1
tail :: List Int = [2, 3, 4, 5]

-> [1, 2, 3] ++ [4, 5, 6]
:: List Int = [1, 2, 3, 4, 5, 6]

-> [1, 2, 3, 4, 5, 6] \\ [1, 3, 5]
:: List Int = [2, 4, 6]

-- Add indices to all `a` elements.
-> a = [10, 20, 30, 9]
-> zip (^ #a) a
:: List (Int, Int) = [
     [(0, 10),
      (1, 20),
      (2, 30),
      (3, 9)]

-- Find indices in `a` that exist in `b`.
-> a = [10, 20, 30, 9]
-> b = [2, 50, 10, 30]
-> select (a in? b) (^ #a)
:: List Int = [2, 3]

-- Numeric functions work with collections too.
-> [4, 2, 3] + [8, 5, 7]
:: List Int = [12, 7, 10]


--
-- Tuples
--

-- Tuples are heterogeneous fixed-size data containers.
-> (1, 'a', "hello", 1..10)
:: (Int, Char, String, Range Int) = (1, 'a', "hello", 1..10)

-- Tuples can be used to bind multiple values at once. Also parenthesis are optional.
-> a, b = 42, 'λ'
a :: Int  = 42
b :: Char = 'λ'

-> a, head & tail = "Свобода", [1, 2, 3, 4]
a    :: String   = "Свобода"
head :: Int      = 1
tail :: List Int = [2, 3, 4]


--
-- Types
--

-- Type annotations can be used anywhere, even in-lined with expressions.
-> "Hello " :: String + "World!"
 = "Hello World!" :: String

--
-- Records
--

-- A record is a tuple with labeled values.
-> a = { x = 2, y = 3 }
:: { x :: int, y :: int } = { x = 2, y = 3 }

-- The previous record was an example of an anonymous record type.
-- The record can be defined as a type first.
-> type Point = { x :: int, y :: int }
-> p = { x = 2, y = 3 }
:: Point = { x = 2, y = 3 }

-- Record update syntax: change the value of one of the fields.
-> { p with x = p.x + 100 }

--
-- Functions
--

-- Function calls start with a function name and arguments separated with spaces.
-> print "Hello"
"Hello"

-> sum 2 (1 + 1)
:: Int = 4

-- Function application has precedence over operators.
-> sum 1 1 * 2    -- Will be parsed as `(sum 1 1) * 2`.
:: Int = 4

-- Lambda functions are created with `->` operator.
-> n -> n * n
:: Int -> Int
-> (n -> n * n) 2
:: Int = 4
-> sum = x y -> x + y
:: Int -> Int -> Int

-- A function that computes the average of a list of integers.
-> avg = xs -> reduce (+) xs / #xs
:: List Int -> Float

-- Implicit lambda function:
-> 2 + \x      -- Is equivalent to `x -> 2 + x`
:: Int -> Int

-- Filter even numbers
-> List.filter (\n % 2 == 0) [1, 2, 3, 4, 5, 6]
:: List Int = [2, 4, 6]


--
-- Optionals
--

-- To express a possible absence (and therefore presence) of values, an
-- optional type can be used.
-> Some 42
:: Int? = Some 42

-> None
:: a? = None

-- Optional types end with an interrogation point `a?`.
-- To force an optional value the exclamation point can be used `a!`.
-- Warning: if the value is None an exception will be raised.

-> (Some 42)!
:: Int = 42
-> None!
 * NoValue (@32, 0/0): optional has no value

-> List.head
:: [a] -> a?
-> List.head (..10)
:: Int? = Some 0
-> List.head (..10)!
:: Int = 0

-- You can provide a default value in case the optional has no value.
-> 2 + List.head [] ? 0
:: Int = 2

-> List.map
List.map :: (a -> b) -> [a] -> [b]

-> map (1 + \x) (1 .. 5)

-- Pattern matching lambda.
-> hello = None -> "Hello World" | Some name ->  "Hello " + name
 = hello :: String? -> String

-> hello!

-- String interpolation is supported with `%` operator.
--
hello ~name (lang = "en") =
   print "%(greeting lang), %(String.capitalize name)!"
     where greeting = do
       | "en" -> "Hello"
       | "pt" -> "Olá"
       | "ru" -> "Привет"
       |  _   -> fail "Unsuported language."
     end
hello :: String -> String -> ()

-- String interpolation is supported with `%` operator.
-> def hello ~name ~(lang = "en")
     print "%(greeting lang), %(String.capitalize name)!"
       where greeting = do
         | "en" -> "Hello"
         | "pt" -> "Olá"
         | "ru" -> "Привет"
         |  _   -> fail "Unsuported language."
       end
   end

hello :: name: String -> lang: String? -> ()

-- Regular positional application can be used if the types match.
-> hello "Alice" "en"
"Hello, Alice!"

-- Named keyword application.
-> hello name: "Alice" lang: "pt"
"Olá, Alice!"

-- The order of the keyword arguments does not have to be the same as in
-- the definition. The remaining positional arguments will be applied by
-- the provided order.
-> map (hello lang: "pt") ["Bob" "Ana" "Tom"]
 = ["Hello, Bob!" "Hello, Ana!" "Hello, Tom!"]

-> map (hello name: "Ana" \lang) ["pt" "en" "run"]
 = ["Olá, Bob!" "Hello, Ana!" "Привет, Tom!"]

-- Named keyword application with scoped variable.
-> hello ~lang name: "Alice"
 = () :: unit

-- The previous application is equivalent to:
-> hello lang: lang name: "Alice"
 = () :: unit

-- Recursive factorial function implementation.
-> factorial = 0 -> 1
 >           | n -> n * factorial (n - 1)
 = factorial :: Int -> Int

-- Function composition and reverse application.
-> (1 .. 10) |> filter even |> reverse |> take 3
 = [6 4 2]

-> iterate (+ "a") "" |> take 5 |> tail |> filter (\s -> length s < 4)
 = ["a", "aa", "aaa"] :: string list

-- Operators are functions.

-> (+)
 = (+) :: {Number a} -> a -> a -> a

-> help (+)
 = (+) :: {Number a} -> a -> a -> a

   Produces a sum of two numerical values.
   The parameters of the sum function must implement the Number interface.

-> help help
 = help :: a -> a

   Help function.
   Acts as an identity function and prints expression docstring.


-- Sum all numbers in a list:
-> reduce (+) [1 .. 5]
 = 15 :: Int

-- Function definition.
-- Finds the maximum number in a list.
-> max list = reduce (a b -> if (a > b) then: a else: b) list
 = max :: List Int -> Int

-> max [2, 10, 3, 6, 9, 9]
 = 10

-- `for` macro iterates on a collection without producing values.
-> for i <- (1 .. 3)
     print ("Number: " + (i + 2)::String)
   end
Number: 3
Number: 4
Number: 5

-> last list =
     case list
       | []     -> None
       | [x]    -> Some x
       | x & xs -> last xs
     end
last :: [a] -> a?

-- Some HTML

-> div class: "menu-container"
    ul id: "menu" class: "default-menu":
        map (li class: "menu-item") ["Home" "Products" "Contacts"]
   end

-- `:` is a right associative function application operator, similar to Haskell's `$`.

--
-- Modules
--

-> interface Comparable a
     type Ordering = LT | EQ | GT
     compare :: a -> a -> Ordering
   end

-> module Comparable {int}
     compare x y =
         cond
           | x == y -> EQ
           | x >  y -> GT
           | x <  y -> LT
         end
   end

 -- Function definition with docstring.

-> "Quick-sort sorting algorithm."
   def quicksort list
     case list
       | [] -> []
       | x & xs -> head + [x] + tail
         where head = quicksort (filter (e ->      e < x)  xs)
               tail = quicksort (filter (e -> not (e < x)) xs)
     end
   end
quicksort :: {Ord a} -> [a] -> [a]


-- Print function definition.

-> print :: {Show a} -> [a] -> end: String -> sep: String -> Unit
-> print args... (end = "\n") (sep = " ") =
    IO.write ((String.join (map show args) with: sep) + end) to: IO.stdout

-> print "Hello" "World!" sep: ", "
Hello, World!


-- Function definition with meta-data.

{doc: "Produces a list of integers given the `start` and the `end`."
 added: 1.0, author: "Rizo Isrof"}
function range (from start = 0) (to stop) (by step = 1) -> List Int
  if | start == stop -> []
     | else -> [start & (range (start + 1) stop step)]
end
:: range :: from: Int? -> to: Int -> by: Int? -> List Int

-> range from: 10 to: 20 by: 5
:: List Int = [10, 15, 20]

```