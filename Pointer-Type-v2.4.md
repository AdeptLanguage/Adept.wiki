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
- [`&`](Address-of-Operator-v2.4) to obtain a memory address
- [`*`](Dereference-Operator-v2.4) to dereference a pointer
- [`.`](Field-Access-v2.4) to access a field