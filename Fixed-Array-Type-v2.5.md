# Fixed Array Type
Fixed array types start with a positive integer indicating their length:
```
16 int
```

Since it's a type modifier, it can be repeated or combined with other type modifiers:
```
4 4 float
*10 10 10 bool
$#N 2 double
```

### Alternative Notation
In some cases, the following is allowed as an alternative syntax:
```
[16] int
```
For the remaining cases, the "`:` before type" syntax must be used for it to be allowed. The most prominent example of where this is the case, is variable declarations:
```
my_values: [16] int
```

### Accessing Elements
Elements can be accessed using the [`[]` operator](Element-Access-v2.5)

```
matrix[0] = 1.0f
```

### Conversion to Pointer
In some situations, obtaining the pointer to a fixed array is desired. In order to do this, you can do one of the following:
- `&my_fixed_array[0]`
- `my_fixed_array at 0`
- `&my_fixed_array as *ElementType`
- `cast *ElementType &my_fixed_array`

### Obtaining the Length
Rather than hard-coding the length of a fixed array, you can do this:
```
my_array_length usize = sizeof(my_array) / sizeof ElementType
```

### Polymorphic Fixed Array Lengths
In order to allow for fixed arrays of any size as function/method arguments, the polycount type modifier can be used:
```
func reverseFixedArray(array $#N $T) $#N $T {
   // ...
}
```
For more information on polymorphic fixed arrays, see [polycount type modifiers](Polycount-Fixed-Array-Type-v2.5)
