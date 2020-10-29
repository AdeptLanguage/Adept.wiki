# While Statement
While statements are used to conditionally execute a block of code while a condition is true
```
while condition {
    // ...
}
```
```
while(condition){
    // ...
}
```
```
while condition,  // ...
```
```
while condition   // ...
```
```
while(condition)  // ...
```
```
while(condition), // ...
```

### Execution Condition
If the condition is [`true`](bool-literal-v2.4), then the code inside the block will be executed or be re-executed

### Usage example
```
import basics

func main {
    value int = scanInt("Please don't enter 10: ")
    
    while value != 10 {
        value = scanInt("Please don't enter 10: ")        
    }
    
    print("You entered 10, goodbye")
}
```

### Break and Continue
Both [`break`](Break-Statement-v2.4) and [`continue`](Continue-Statement-v2.4) apply to `while` statements