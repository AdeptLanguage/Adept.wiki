# Function Aliases
Function aliases can be used to have multiple names refer to the same function definition
```
func alias myFunctionAlias => realFunction
func alias myFunctionAlias(ArgType1, ArgType2, ArgTypeN) => realFunction
```


### Target Determination
If the argument types of the function alias are specified, then they will be used to determine which implementation function to use. Otherwise, the first function that has the specified implementation name will be chosen.

If no argument types are specified and there are multiple implementation possibilities, then a warning will be raised.

