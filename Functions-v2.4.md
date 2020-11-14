# Functions
Functions are blocks of code that take zero or more parameters and optionally return a value.

## Declaration
There are multiple syntaxes for declaring functions, each varying in style preferences and specificity.

All function declarations are a combination of the following:
- `func` keyword
- [function name](Function-Names-v2.4)
- parameters  (*sometimes omitted*)
- return type (*sometimes omitted*)
- block or expression

You can declare a function using any of the following syntax styles.
#### Standard Syntax
```
func myFunction {}

func myFunction ReturnType {}

func myFunction(arg_name ArgType, arg_name ArgType) {}

func myFunction(arg_name ArgType, arg_name ArgType) ReturnType {}

func myFunction ReturnType = return_value

func myFunction(arg_name ArgType, arg_name ArgType) ReturnType = return_value
```
#### Alternative Syntax 1
```
myFunction :: func {}

myFunction :: func ReturnType {}

myFunction :: func (arg_name ArgType, arg_name ArgType) {}

myFunction :: func (arg_name ArgType, arg_name ArgType) ReturnType {}

myFunction :: func ReturnType = return_value

myFunction :: func (arg_name ArgType, arg_name ArgType) ReturnType = return_value
```
#### Alternative Syntax 2
```
myFunction :: func {}

myFunction :: func : ReturnType {}

myFunction :: func (arg_name : ArgType, arg_name : ArgType) {}

myFunction :: func (arg_name : ArgType, arg_name : ArgType) : ReturnType {}

myFunction :: func : ReturnType = return_value

myFunction :: func (arg_name : ArgType, arg_name : ArgType) : ReturnType = return_value
```

### Parameters
Function parameters are always given as a list of [argument names](Function-Argument-Names-v2.4) and argument types all surrounded by parentheses. When there are zero parameters, the parameter list can be omitted, or an empty parameter list `()` can be used.

##### Examples (Standard Syntax)
```
(name String)
```
```
(name String, age int)
```
```
(firstname, lastname String)
```
##### Examples (Alternative Syntax)
```
(name: String)
```
```
(name: String, age: int)
```
```
(firstname, lastname: String)
```
#### Compound Parameters
If multiple parameters in a row have the same argument type, then the shared argument type doesn't have to be specified multiple times.

For example
```
func setPosition(x float, y float, z float) void { /* ... */ }
```
can be abbreviated as
```
func setPosition(x, y, z float) void { /* ... */ }
```
or even
```
func setPosition(x, y, z float) { /* ... */ }
```

#### Default Values
Default values can be specified for each argument, and if the argument is missing when the function is called, then it will automatically be filled in with the default value.
```
func sum(a double = 0.0, b double = 0.0, c double = 0.0) double {
    return a + b + c
}
```
Default values can be specified per argument or argument group, depending on syntax.

For example, the following applies to all `a`, `b`, and `c`
```
func sumB(a, b, c double = 0.0) double {
    return a + b + c
}
```
But default values can also be specified per argument when using a shared argument type:
```
func sumC(a = 1.0, b = 2.0, c double = 3.0) double {
    return a + b + c
}
```

Default argument values are evaluated in the context of the callee, and are unique to each call.
```
import basics

func getDefaultName() String {
    print("Getting default name...")
    return "Isaac"
}

func welcome(name String = getDefaultName()){
    print("Welcome " + name)
}

func main {
    welcome()
    welcome()
}
```
```
Getting default name...
Welcome Isaac
Getting default name...
Welcome Isaac
```

#### POD Parameters
Arguments that are marked as [`POD`](POD-v2.4) (plain-old-data), are immune to [`__pass__`](Intrinsic-Procedure-__pass__-v2.4) and [`__defer__`](Intrinsic-Procedure-__defer__-v2.4) management procedures.

#### C-style Variadic Arguments
C-style variadic arguments can be used for a function, using `...`
```
func myCStylePrintf(format *ubyte, ...) int { /* ... */ }
```
C-style variadic arguments do not support structure types, or other composite types. Unless compatibility with C is desired, it is recommended to use Adept-style variadic arguments instead.

#### Adept-style Variadic Arguments
Adept-style variadic arguments can be used for a function, using `...` followed by a variable name to hold the variadic argument array.
```
import VariadicArray

func myPrintf(format String, ... arguments) int { /* ... */ }
```

For most cases, the type of the variadic argument list received, will be the standard library type [`VariadicArray`](VariadicArray-v2.4).

### Parameter Data-Flow Annotations
The keywords `in`, `out`, and `inout` can be used to help document the data flow of a function.
```
func sum(in a, b int, out result *int) {
    *result = a + b
}
```
They only exist to help the programmer, and do NOT actually enforce data flows.

See [data flow annotations](Data-Flow-Annotations-v2.4) for more information.

### Return Type

The return type is specified after the parameter list. If there isn't any return type, then it can be omitted, or [`void`](void-v2.4) can be used in place.

### Modifiers
The `stdcall` modifier can be used to tell the compiler that a function should use the stdcall calling convention.
```
stdcall test(a int, b float) long {
    /* ... */
}
```

The `verbatim` modifier can be used to disable auto-generation of certain management procedures. Generally it's used on `__pass__` and `__defer__` management definitions.
```
verbatim func __defer__(this *MyStruct) {
    // 'verbatim' tells the compiler to not automatically call '__defer__' on children of 'this'
}
```
```
verbatim func __pass__(my_struct_value POD MyStruct) MyStruct {
    // 'verbatim' tells the compiler to not automatically call '__pass__' on children of 'my_struct_value'
}
```

The `implicit` modifier can be used to promote the `__as__` management procedure so the compiler will preform implicit conversions used it.
```
implicit func __as__(my_number MyNumber) double {
    // 'implicit' makes it so that values of type 'MyNumber' can be converted to 'double' without explicitly using 'cast' or 'as'
}
```

### Intrinsic Procedures
Some functions and methods have special intrinsic purposes. They are:
- [`main`](main-v2.4)
- [`__as__`](Intrinsic-Procedure-__as__-v2.4)
- [`__pass__`](Intrinsic-Procedure-__pass__-v2.4)
- [`__defer__`](Intrinsic-Procedure-__defer__-v2.4)
- [`__access__`](Intrinsic-Procedure-__access__-v2.4)
- [`__array__`](Intrinsic-Procedure-__array__-v2.4)
- [`__length__`](Intrinsic-Procedure-__length__-v2.4)
- [`__assign__`](Intrinsic-Procedure-__assign__-v2.4)
- [`__equals__`](Intrinsic-Procedure-__equals__-v2.4)
- [`__not_equals__`](Intrinsic-Procedure-__not_equals__-v2.4)
- [`__less_than__`](Intrinsic-Procedure-__less_than__-v2.4)
- [`__greater_than__`](Intrinsic-Procedure-__greater_than__-v2.4)
- [`__less_than_or_equal__`](Intrinsic-Procedure-__less_than_or_equal__-v2.4)
- [`__greater_than_or_equal__`](Intrinsic-Procedure-__greater_than_or_equal__-v2.4)
- [`__add__`](Intrinsic-Procedure-__add__-v2.4)
- [`__subtract__`](Intrinsic-Procedure-__subtract__-v2.4)
- [`__multiply__`](Intrinsic-Procedure-__multiply__-v2.4)
- [`__divide__`](Intrinsic-Procedure-__divide__-v2.4)
- [`__modulus__`](Intrinsic-Procedure-__modulus__-v2.4)

### Foreign Functions
Functions defined in other programming languages can be declared using the `foreign` keyword.
```
foreign printf(*ubyte, ...) int
```
See [foreign functions](Foreign-Functions-v2.4) for more information.

### Externally Visible Functions
Functions can be made externally visible by using the `external` keyword
```
external func sum(a, b int) int {
    return a + b
}
```
See [externally visible functions](Externally-Visible-Functions-v2.4) for more information.

### Single Line Functions
When a function only performs a simple operation to return a value, it can be abbreviated by substituting the code block with an `=` sign followed by an expression that represents the return value

For example
```
func sum(a, b int) int {
    return a + b
}
```
can be abbreviated as
```
func sum(a, b int) int = a + b
```

### Polymorphic Functions
Polymorphic functions are functions that can operate on multiple types.

They are declared like normal functions, expect they use [polymorphic types](Polymorph-v2.4) within their arguments and/or return type.
```
func difference(a, b $T) $T {
    return a - b 
}
```

### Function Aliases
Function aliases can be used to have multiple names refer to the same function definition
```
func alias println(String) => print
```
See [function aliases](Function-Aliases-v2.4) for more information.

### Multiple Possibilities
When multiple possible functions exist with the same name, then the rules for function resolution will be applied to determine which one is used.

See [function calls](Function-Call-v2.4) for more information.