# String Literal
[`String`](https://github.com/IsaacShelton/Adept/wiki/String-v2.4) literals are strings surrounded with double quotes:
```
“Hello World”
```
```
“John”
```
```
“Welcome, Isaac Shelton.”
```

### Requirements
In order to create `String` literals, the types `String` and `StringOwnership` must defined. These are defined in `2.4/String.adept` and `2.4/StringOwnership.adept` within the standard library and should be used in a majority of cases instead of custom `String` and `StringOwnership` types. Both requirements are satisfied if `2.4/basics.adept` is imported.

### Ownership
String literals are references to constant global memory, and therefore have the `StringOwnership::REFERENCE` ownership.

They should **NEVER** be modified without first making a copy via `make()` or `clone()`.