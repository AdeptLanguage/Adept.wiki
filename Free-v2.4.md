# Free
One way to dynamically deallocate memory, is calling `free()` with a pointer value.

```
free(my_pointer)
```

## Requirements
In order to use `free()`, you must import one or more of the following:
- `2.4/cstdlib.adept` (*recommended*)
- `sys/cstdlib.adept`
- `2.4/basics.adept`

## `delete` vs `free()`
[`delete`](Delete-v2.4) and [`free()`](Free-v2.4) are identical
