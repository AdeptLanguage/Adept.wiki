# Return Statement
Return statements return a value from a function
```
return my_value
```

### Requirements
In order to return a value from a function, the value must be of the same or similar type as the function’s return type

### Deference
All [`defer`](Defer-Statement-v2.5)ed statements will be unwound when reaching a `return` statement, just as if all parent scopes are closed