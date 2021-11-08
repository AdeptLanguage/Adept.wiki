# Loop Labels
Loop labels allow for performing certain actions with regards to a specific loop
```
for outer_loop : (i usize = 0; i < 10; i++){
    for inner_loop : (j usize = 0; j < 10; j++){
        if i + j == 16, break outer_loop
    }
}
```
See [conditional statements](Conditional-Statements-v2.5) and [`break` and `continue`](Break-And-Continue-v2.5) for more information