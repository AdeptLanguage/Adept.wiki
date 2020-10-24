# Polymorph
Polymorphs are compile-time type variables.

They are identifiers prefixed with `$`.
```
$T
$Key
$Value
```

In order for polymorphs to be used, they must exist within the declaration of a function/method.

```
func sum(a $T, b $T) $T {
    return a + b
}
```

Polymorphs with the same name will only match against a single type. For example, the above `sum` function can be called as `sum("Hello ", "World!")`, but not as `sum("Hello", 10)`. This is because `$T` would not be consistent with the arguments types of [`String`](String-v2.4) and [`long`](long-v2.4).