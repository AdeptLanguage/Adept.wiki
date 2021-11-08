# != Operator
The `!=` operator is used for testing for inequality between two values.

```
1 != 2
```

### Override
The `!=` operator can be defined for additional types or type combinations with the following:
```
func __not_equals__(a $A, b $B) bool
```
where `$A` and `$B` are any valid types

See [`__not_equals__`](Intrinsic-Procedure-__not_equals__-v2.5) for more information.