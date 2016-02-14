## Definitions

- `=`, `let`, `where`

```haskell
name = value

let name = value
    name = value
    ...
in
  expr

expr where name = value
           name = value
           ...
```