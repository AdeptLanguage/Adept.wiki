# And Operator
The `and` operator is used for performing the logical-and operation on two boolean-like types.

```
true and false
```

### Precedence
The `and` operator does the same thing as the [`&&`](Uber-And-Operator-v2.5) operator, except that it has lower precedence. Because `and` has lower precedence, it will be evaluated after `||`/`&&` expressions.

```
a and b || c
```
is the same as
```
a and (b or c)
```

### Short Circuiting
If the first value is [`false`](bool-literal-v2.5), then the second value will not be evaluated.