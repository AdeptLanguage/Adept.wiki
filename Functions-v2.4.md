# Functions

- [Function names](Function-Names-v2.4)
- [Argument names](Function-Argument-Names-v2.4)
- Argument types
- Argument data flow annotations
- Plain-Old-Data arguments
- Default arguments
- Return type
- Traits
  - Foreign Functions
  - Variable Argument Functions
  - The Main Function
  - Stdcall Functions
  - Implicit Functions
- One-line Functions
- Function Aliases
- Polymorphic Functions
- Other Notes
  - Multiple Possibilities
  - Special Purpose Functions
  - Multiple consecutive arguments of the same type

## Declaration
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
