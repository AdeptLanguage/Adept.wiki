# If Statement
If statements are used to conditionally execute a block of code
```
if condition {
    // ...
}
```
```
if(condition){
    // ...
}
```
```
if condition,  // ...
```
```
if condition   // ...
```
```
if(condition)  // ...
```
```
if(condition), // ...
```

### Execution Condition
If the condition is [`true`](bool-literal-v2.5), then the code inside the block will be executed

### Else Clause
If the condition is [`false`](bool-literal-v2.5), then other code can be executed instead by specifying an `else` block
```
else {
    // ...
}
```
```
} else {
    // ...
}
```
```
else // ...
```
```
else if // ...
```
```
elif // ...
```

### Usage example
```
import basics

func main {
    age int = scanInt("How old are you? ")
    
    if age >= 18 {
        print("You are an adult")
    } else {
        print("You are a child")
    }
}
```
