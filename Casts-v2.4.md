# Casts
There are two types of casts:
```
value as Type
```
and
```
cast Type value
```

Both do the same thing, they just have different syntax.

### Primitive Value Casting
All primitive types can be casted to and from each other.
```
10 as float
3.1415f as uint
sizeof bool as double
```

### Arbitrary Pointer Casting
Pointers can be casted to and from each other, regardless of what type they point to.
```
value1 ptr = null
value2 *int = value1 as *int
value3 *double = cast *double value3
value4 *<float> List = value3 as *<float> List
```