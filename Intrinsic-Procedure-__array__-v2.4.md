# '\_\_array\_\_' method
The `__array__` method can be defined in combination with [`__length__`](Intrinsic-Procedure-__length__-v2.4) to allow additional types to be used with the [`each-in`](Each-in-Statement-v2.4) loop.
```
func __array__(this *MyArrayLike) *$T {

}
```
The return value is a primitive array pointer, where `$T` is the element type.

The returned pointer must remain valid until the subject value is destroyed or modified.