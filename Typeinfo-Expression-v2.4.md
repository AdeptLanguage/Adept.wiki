# Typeinfo Expression
The runtime-type information of a type can be obtained at compile-time by using the `typeinfo` keyword followed by a type
```
typeinfo int
typeinfo <String> List
typeinfo *ubyte
```

### Result Value
The resulting value of the expression is a [`*AnyType`](AnyType-v2.4) which points to the runtime type information. Multiple `typeinfo` expressions given the same type are guaranteed to return the same pointer value. Therefore, the following is always true:
```
typeinfo $T == typeinfo $T
```
where `$T` is any valid type

