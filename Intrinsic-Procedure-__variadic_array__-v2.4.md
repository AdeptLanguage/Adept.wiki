# '\_\_variadic\_array\_\_' function
The `__variadic_array__` function can be defined to specify how Adept-style variadic arguments are passed

```
func __variadic_array__(pointer ptr, bytes usize, length usize, _maybe_types ptr) $V {

}
```
where `$V` is the type that will be used for variadic arrays

- `pointer` - Pointer to temporary stack allocated variadic arguments, stored with no alignment
- `bytes` - Total bytes of all variadic arguments combined, without alignment
- `length` - Total number of variadic arguments
- `_maybe_types` - Temporary stack allocated array of type `**AnyType`, will be null if RTTI is disabled

This is usually not defined by the user, instead [`2.4/VariadicArray.adept`](Variadic-Array-v2.4) provides the common definition used by most programmers