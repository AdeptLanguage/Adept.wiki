# Until Statement
Until statements are used to conditionally execute a block of code until a condition is true
```
until condition {
    // ...
}
```
```
until(condition){
    // ...
}
```
```
until condition,  // ...
```
```
until condition   // ...
```
```
until(condition)  // ...
```
```
until(condition), // ...
```

### Execution Condition
If the condition is [`false`](bool-literal-v2.4), then the code inside the block will be executed or be re-executed

### While vs Until
`until` is the negated version of the [`while`](While-Statement-v2.4) statement

### Usage example
```
import basics

func main {
    value int = scanInt("Please don't enter 10: ")
    
    until value == 10 {
        value = scanInt("Please don't enter 10: ")        
    }
    
    print("You entered 10, goodbye")
}
```

### Break and Continue
Both [`break`](Break-Statement-v2.4) and [`continue`](Continue-Statement-v2.4) apply to `until` statements