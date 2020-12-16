# Runtime Type Information
Unless runtime type information is disabled, type information for every type in the program is available at runtime.

This is very powerful, since it allows us to operate on arbitrary data structures.

### Intrinsic Type Information
When runtime type information isn't disabled, there will be three global pseudo-variables.

| Name                 | Type        | Description |
| -----------          | ----------- | ----------- |
| `__types__`          | [`**AnyType`](AnyType-v2.4) | Primitive array containing every type                 |
| `__types_length__`   | [`usize`](usize-v2.4)       | Number of types in `__types__`                        |
| `__types_kinds__`    | [`**ubyte`](ubyte-v2.4)     | Primitive array containing the name of each type kind |
