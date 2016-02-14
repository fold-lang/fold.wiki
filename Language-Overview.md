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