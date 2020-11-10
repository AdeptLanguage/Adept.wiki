# '\_\_modulus\_\_' function
The `__modulus__` function can be defined to allow additional types to be used with the modulo [`%`](Modulo-Operator-v2.4) operator.

```
func __modulus__(a $A, b $B) $C {

}
```
where `$A`, `$B` and `$C` are any valid types

### Usage Example
```
import basics

struct ModIsAlwaysFive ()

func __modulus__(_unused_a, _unused_b ModIsAlwaysFive) int {
    return 5
}

func main {
    x ModIsAlwaysFive
    
    printf("x % x = %d\n", x % x)
}
```
```
x % x = 5
```