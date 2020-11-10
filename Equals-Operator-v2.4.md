# == Operator
The `==` operator is used for testing for equality between two values.

```
1 == 2
```

### Override
The `==` operator can be defined for additional types or type combinations with the following:
```
func __equals__(a $A, b $B) bool
```
where `$A` and `$B` are any valid types

See [`__equals__`](Intrinsic-Procedure-__equals__-v2.4) for more information.