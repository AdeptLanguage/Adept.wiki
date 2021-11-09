# Embed Expression
The `embed` keyword can be used read a file at compile-time and inject its contents as a [`String`](String-v2.5)
```
embed "filename.txt"
```

### Resulting Value
The resulting value will be a [`String`](String-v2.5) which contains the contents of the specified file at compile-time

