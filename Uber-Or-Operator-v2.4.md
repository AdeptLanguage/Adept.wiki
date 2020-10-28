# || Operator
The `||` operator is used for performing the logical-or operation on two boolean-like types.

```
true || false
```

### Precedence
The `||` operator does the same thing as the [`or`](Or-Operator-v2.4) operator, except that it has higher precedence. Because `||` has higher precedence, it will be evaluated before `or`/`and` expressions.

```
a and b || c
```
is the same as
```
a and (b or c)
```

### Short Circuiting
If the first value is [`true`](bool-literal-v2.4), then the second value will not be evaluated.