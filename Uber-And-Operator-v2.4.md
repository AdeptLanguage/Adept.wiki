# && Operator
The `&&` operator is used for performing the logical-and operation on two boolean-like types.

```
true && false
```

### Precedence
The `&&` operator does the same thing as the [`and`](And-Operator-v2.4) operator, except that it has higher precedence. Because `&&` has higher precedence, it will be evaluated before `or`/`and` expressions.

```
a or b && c
```
is the same as
```
a or (b and c)
```

### Short Circuiting
If the first value is [`false`](bool-literal-v2.4), then the second value will not be evaluated.