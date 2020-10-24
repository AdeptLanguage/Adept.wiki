# Loose Polymorph
Loose polymorphs are a type of [polymorph](Polymorph-v2.4) that are prefixed with `$~` instead of `$`.
```
$~T
$~IndexType
```

They will match to the first compatible type, but they also allow for some conversion between primitive types. Implicit conversion of primitive types is allowed between two values which are both integers values, or both floating-point values.

```
func sum(a, b $~T) $T {
    return a + b
}
```

For example, the above can be called as `sum(10uz, 13si)` or `sum('A'ub, 3)`. The return type is the first match of `$~T`, so the `sum(10uz, 13si)` would return a [`usize`](usize-v2.4) and `sum('A'ub, 3)` would return a [`ubyte`](ubyte-v2.4).