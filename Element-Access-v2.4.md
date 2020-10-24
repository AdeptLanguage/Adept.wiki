# Element Access
Elements of an array-like value can be accessed using the `[]` operator and providing an index.
```
array_like[index]
```

### Zero-Based Indices
All indices start at zero, so in order to retrieve the first element, you use the zeroth index:
```
array_like[0]
```

### What Qualifies as an Array-like
Array-like values include:
- Pointers
- Fixed Arrays
- [`List`](List-v2.4)
- [`Array`](Array-v2.4)
- [`String`](String-v2.4)
- Other values that have a corresponding `__access__` method

### Result Value
The resulting value will be the mutable value at the supplied index