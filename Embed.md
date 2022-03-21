# Embed Expression
The `embed` keyword can be used read a file at compile-time and inject its contents as a [`String`](String)
```
embed "filename.txt"
```

### Resulting Value
The resulting value will be a [`String`](String) which contains the contents of the specified file at compile-time

