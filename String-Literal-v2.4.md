# String Literal
[`String`](String-v2.4) literals are strings surrounded with double quotes:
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
In order to create [`String`](String-v2.4) literals, the types [`String`](String-v2.4) and [`StringOwnership`](StringOwnership-v2.4) must defined.

In order to satisfy these requirements, you can do one of the following:
- Import `2.4/String.adept` or `2.4/basics.adept`
- Declare your own version of the `String` type  **(deprecated)**

### Ownership
String literals are references to constant global memory, and therefore have the `StringOwnership::REFERENCE` ownership.

They should **NEVER** be modified without first making a copy via `make()` or `clone()`.

