# = Operator
The `=` operator is used for assigning a value to a piece memory

```
x = 3
```

It can only be used as a statement, and the first operand must be mutable.

### Override
The `=` operator can be defined for non-standard types by declaring an `__assign__` method.
```
func __assign__(this *T, other T) {

}
```
See [`__assign__`](__assign__-v2.4) for more information.