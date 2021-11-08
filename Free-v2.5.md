# Free
One way to dynamically deallocate memory, is calling `free()` with a pointer value.

```
free(my_pointer)
```

## Requirements
In order to use `free()`, you must import one or more of the following:
- `2.5/cstdlib.adept` (*recommended*)
- `sys/cstdlib.adept`
- `2.5/basics.adept`

## `delete` vs `free()`
[`delete`](Delete-v2.5) and [`free()`](Free-v2.5) are identical
