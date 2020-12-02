# Global Variables
Global variables are variables that persist for the entire duration of the program.

### Declaration
Global variables are declared using an identifier followed by a type while in the global scope.
```
my_global_variable Type
```

### Initial Value
Global variables can be given an initial value, which will be assigned at the beginning of the program
```
target_fps int = 60
```

### Usage Example
```
import basics

custom_greeting String = "Hi "

func main {
    greet("Isaac")
    
    custom_greeting = "Hello "
    greet("Ryan")
    
    custom_greeting = "Welcome "
    greet("John")
}

func greet(name String) {
    print(custom_greeting + name)
}
```