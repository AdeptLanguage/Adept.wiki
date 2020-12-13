# Block Scope
Block scopes are a type of [scope](Scope-Rules-v2.4) that exists inside of a [function scope](Function-Scope-v2.4)

### Example
Every `HERE` represents where a block scope exists
```
func myExampleFunction {
    if my_condition {
        HERE
    }
    if my_condition, HERE
    if my_condition HERE
    if(my_condition) HERE
    
    // same rules apply to other types of conditionals
}
```

### Caution
A common mistake is to not take into account values that use ownership-based memory management inside of block scopes.

For example
```
import basics

func main {
    name String
    
    if true {
        new_name String = scan("Enter your name: ")
        
        name = new_name // BAD!!!
    }
    
    print(name)
}
```
will crash, since `new_name` is destroyed by the time we are trying to use the string view `name` which references `new_name`.

This can easily be fixed by transferring ownership from `new_name` to `name`, so that the string data will outlive the scope of `new_name`. For [`String`](String-v2.4), we can use the `commit` method.
```
import basics

func main {
    name String
    
    if true {
        new_name String = scan("Enter your name: ")
        
        name = new_name.commit() // GOOD
    }
    
    print(name)
}
```
For more in-depth information about String scoping specifically, see [String](String-v2.4)