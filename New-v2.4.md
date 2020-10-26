# New
One way to dynamically allocate memory, is using `new`.

### `new`
```
new Person
```

### `new undef`
By default, memory allocated with `new` with be zero-initialized. If this is undesired, you can insert `undef` after the `new` keyword in order to leave the allocated memory undefined.

```
new undef Person
```

## `new` vs `malloc()`

## Other ways of Dynamically Allocating
You can optionally use `malloc()`/`free()` instead of `new`/`delete`


See [here](New-and-Delete-v2.4) for more information