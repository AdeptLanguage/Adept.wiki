# Polymorph
Polymorphs are compile-time type variables.

They are identifiers prefixed with `$`.
```
$T
$Key
$Value
```

In order for polymorphs to be used, they must exist within the declaration of a [function](Functions-v2.4), [method](Methods-v2.4) or [struct](Structures-v2.4).

```
func sum(a $T, b $T) $T {
    return a + b
}

struct <$T> Triplet (first, second, third $T)
```

Polymorphs with the same name will only match against a single type. For example, the above `sum` function can be called as `sum("Hello ", "World!")`, but not as `sum("Hello", 10)`. This is because `$T` would not be consistent with the arguments types of [`String`](String-v2.4) and [`long`](long-v2.4).

## Loose Polymorphs
Polymorphs can be injected with `~` to allow for implicit conversion of primitive types.
```
$~T
```
See [Loose Polymorphs](Loose-Polymorph-v2.4) for more information

## Polymorphic Prerequisites
Sometimes it's desirable for polymorphs to only match certain categories of types. This can be done using [polymorphic prerequisites](Polymorphic-Prerequisites-v2.4):
```
$T~__number__
$T~__primitive__
$T~__signed__
$T~__unsigned__
$T~__struct__
```
See [polymorphic prerequisites](Polymorphic-Prerequisites-v2.4) for more information

## Body Usage
Polymorphs can be used inside of function/method bodies just like concrete types:
```
func sumPlusSizeof(a $T, b $T) $T {
    total $T = a + b
    return total
}
```