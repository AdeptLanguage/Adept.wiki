# Pointer Type
Pointer types are prefixed with an `*`.
```
*Type
```

Since `*` is a type modifier, it can be repeated or combined with other type modifiers:
```
**Type
*100 int
16 16 *int
```

### Usage of Pointers
To operate on pointer values, the following operators are used:
- [`&`](Address-of-Operator) to obtain a memory address
- [`*`](Dereference-Operator) to dereference a pointer
- [`.`](Field-Access) to access a field