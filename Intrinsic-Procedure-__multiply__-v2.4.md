# '\_\_multiply\_\_' function
The `__multiply__` function can be defined to allow additional types to be used with the multiply [`*`](Multiply-Operator-v2.4) operator.

```
func __multiply__(a $A, b $B) $C {

}
```
where `$A`, `$B` and `$C` are any valid types

### Usage Example
```
import basics

struct MultiplicationIsAlwaysFive ()

func __multiply__(_unused_a, _unused_b MultiplicationIsAlwaysFive) int {
    return 5
}

func main {
    x MultiplicationIsAlwaysFive
    
    printf("x * x = %d\n", x * x)
}
```
```
x * x = 5
```