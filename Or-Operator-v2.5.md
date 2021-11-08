# Or Operator
The `or` operator is used for performing the logical-or operation on two boolean-like types.

```
true or false
```

### Precedence
The `or` operator does the same thing as the [`||`](Uber-Or-Operator-v2.5) operator, except that it has lower precedence. Because `or` has lower precedence, it will be evaluated after `||`/`&&` expressions.

```
a or b && c
```
is the same as
```
a or (b and c)
```

### Short Circuiting
If the first value is [`true`](bool-literal-v2.5), then the second value will not be evaluated.