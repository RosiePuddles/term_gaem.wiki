# `:p`
This places a node. This command requires the node code (see table below) and possibly a second argument in brackets to specify the node further.

| Node | Code | Args |
|---|---|---|
| Input | `i` | Ingredient index |
| Output | `o` | None |
| Power | `P` | `l` for power left and `r` for power right |
| Comb1 | `c1` | level |
| Comb2 | `c2` | level |
| Split | `s` | None |
| Merge | `m` | None |
| Pipe | `p` | in/out directions. For example in left and out top would be `lt` |

## Examples
```java
// Place an input node that inputs ingredient 2
:p;i(2)
// Place a pipe going from the bottom on a tile to the right
:p;p(br)
```

# `:d`
Delete a node. That's it

# `:i`
Get info on a node. Tells you everything there is to know really

# `:r`
Gets the recipe for the specified ingredient

## Examples
```java
// Get the recipe for ingredient 3
:r;3
```

# `:q`
Quit. What else do you want me to say