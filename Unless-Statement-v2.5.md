# Unless Statement
Unless statements are used to conditionally execute a block of code
```
unless condition {
    // ...
}
```
```
unless(condition){
    // ...
}
```
```
unless condition,  // ...
```
```
unless condition   // ...
```
```
unless(condition)  // ...
```
```
unless(condition), // ...
```

### Execution Condition
If the condition is [`false`](bool-literal-v2.5), then the code inside the block will be executed

### Else Clause
If the condition is [`true`](bool-literal-v2.5), then other code can be executed instead by specifying an `else` block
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

### If vs Unless
`unless` is the negated version of the [`if`](If-Statement-v2.5) statement

### Usage example
```
import basics

func main {
    age int = scanInt("How old are you? ")
    
    unless age < 18 {
        print("You are an adult")
    } else {
        print("You are a child")
    }
}
```
