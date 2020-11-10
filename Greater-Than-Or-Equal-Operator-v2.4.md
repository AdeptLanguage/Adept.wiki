# >= Operator
The `>=` operator is used for testing whether one value is greater than or equal to another.

```
1 >= 2
```

### Override
The `>=` operator can be defined for additional types or type combinations with the following:
```
func __greater_than_or_equal__(a $A, b $B) bool
```
where `$A` and `$B` are any valid types

See [`__greater_than_or_equal__`](Intrinsic-Procedure-__greater_than_or_equal__-v2.4) for more information.