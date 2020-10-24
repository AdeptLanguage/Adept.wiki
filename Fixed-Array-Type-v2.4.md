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
Elements can be accessed using the [`[]` operator](Element-Access-v2.4)