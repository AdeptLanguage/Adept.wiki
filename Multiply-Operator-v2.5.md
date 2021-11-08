# * Operator (Multiplication)
The `*` operator is used for multiplying two numeric types.

```
1 * 2
```

### Override
The `*` operator can be defined for non-numeric types or type combinations with the following:
```
func __multiply__(a $A, b $B) $C 
```
where `$A`, `$B` and `$C` are any valid types

See [`__multiply__`](Intrinsic-Procedure-__multiply__-v2.5) for more information.

### Other Uses
A common usage of the `*` operator (for non-numeric types) is repeating a [`String`](String-v2.5) value:
```
"\n" * 10
```
Allowed by the following definition:
```
func __multiply__(lhs String, times int) String
```