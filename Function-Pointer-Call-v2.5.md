# Function Pointer Call
Function pointers are called by supplying the function pointer with arguments surrounded by parentheses, separated by commas.
```
my_function_pointer(argument1, argument2, argument3, argumentN)
```

### Argument Passing
Values that have a corresponding [`__pass__`](Intrinsic-Procedure-__pass__-v2.5) function, will be passed through [`__pass__`](Intrinsic-Procedure-__pass__-v2.5) before the function receives them. The function pointer itself, will never be affected by this.

### Result Value
The resulting value is the value returned by the function. If the function returns [`void`](void-v2.5), then it cannot be used within an expression, but only as a statement.

### Neglected Return Values
If the callee returns a value that is ignored and the ignored value has a [`__defer__`](Intrinsic-Procedure-__defer__-v2.5), then the corresponding [`__defer__`](Intrinsic-Procedure-__defer__-v2.5) will implicitly be called on the neglected value.
