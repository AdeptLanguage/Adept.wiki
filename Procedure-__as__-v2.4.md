# '\_\_as\_\_' function
The `__as__` function is used to create [user defined conversions](User-Defined-Casts-v2.4) between types

### Declaration
There are two primary ways of declaring `__as__`.

When using a regular definition, the conversion will require explicit use of [`cast`](Casts-v2.4) or [`as`](Casts-v2.4) to take effect.
```
func __as__(from FromType) ToType {

}
```
```
result ToType = from as ToType
```
When the `implicit` keyword is thrown out in front, then the conversion will not require [`cast`](Casts-v2.4) or [`as`](Casts-v2.4) to take effect. It will perform conversions between types even when the cast is never explicitly invoked.
```
implicit func __as__(from FromType) ToType {

}
```
```
result ToType = from
```
See [user defined conversions](User-Defined-Casts-v2.4) for more information