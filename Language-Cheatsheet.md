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

- `function`, `macro`, `module`, `interface`

```julia
function name arg args...
  ...
end


macro name arg args...
  ...
end

```