# < Operator
The `<` operator is used for testing whether one value is less than another.

```
1 < 2
```

### Override
The `<` operator can be defined for additional types or type combinations with the following:
```
func __less_than__(a $A, b $B) bool
```
where `$A` and `$B` are any valid types

See [`__less_than__`](Intrinsic-Procedure-__less_than__-v2.5) for more information.