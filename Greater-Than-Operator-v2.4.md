# > Operator
The `>` operator is used for testing whether one value is greater than another.

```
1 > 2
```

### Override
The `>` operator can be defined for additional types or type combinations with the following:
```
func __greater_than__(a $A, b $B) bool
```
where `$A` and `$B` are any valid types

See [`__greater_than__`](Intrinsic-Procedure-__greater_than__-v2.4) for more information.