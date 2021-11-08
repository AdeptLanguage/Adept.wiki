# '\_\_length\_\_' method
The `__length__` method can be defined in combination with [`__array__`](Intrinsic-Procedure-__array__-v2.5) to allow additional types to be used with the [`each-in`](Each-in-Statement-v2.5) loop.
```
func __length__(this *MyArrayLike) usize {

}
```
The return value is the number of elements in the array returned by [`__array__`](Intrinsic-Procedure-__array__-v2.5)
