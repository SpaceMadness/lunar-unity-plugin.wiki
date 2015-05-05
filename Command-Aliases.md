# Command Aliases
Lunar Plugin supports aliasing new names for commands and commands chains.  
Usage:
alias <name> <commands>

## Creating Alias
```
> alias list_vectors "cvarlist c_vector"
> list_vectors
  c_vector2 "0 0"
  c_vector3 "0 0 0"
  c_vector4 "0 0 0 0"
```

## Listing Aliases
```
> aliaslist
  list_vectors cvarlist c_vector
```
## Removing Alias
```
> unalias list_vectors
```