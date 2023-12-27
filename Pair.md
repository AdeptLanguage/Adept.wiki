# Pair
`Pair` represents the type of a pair.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `Pair` | ? bytes | Scoped | [`2.7/Pair.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Pair.adept) |
| `AsymmetricPair` | ? bytes | Scoped | [`2.7/Pair.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Pair.adept) |

#### Definition
```
record <$T> Pair (first, second $T)
record <$T, $S> AsymmetricPair (first $T, second $S)
```
where
```
$T and $S are any valid type
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `first` | [`$T`](Polymorph) | First item |
| `second` | [`$T`](Polymorph), [`$S`](Polymorph) | Second item |

### Memory Management
Children are freed when they run out of scope.

### Functions
- `func pair(first, second $T) <$T> Pair`

  (for backwards compatibility)
  
  Constructs a `Pair`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Pair.adept#L6-L8)

- `func asymmetricPair(first $T, second $S) <$T, $S> AsymmetricPair`

  (for backwards compatibility)

  Constructs an `AsymmetricPair`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Pair.adept#L11-L13)

- `func clone(this *<$T> Pair) <$T> Pair` where `$T` and `$S` are clonable. (since v2.8)

  Clones an `Pair` and its elements.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/1179b567c247a0b05aa590b9fe8800d855d11d5d/2.8/Pair.adept#L3-L8)

- `func clone(this *<$T, $S> AsymmetricPair) <$T, $S> AsymmetricPair` where `$T` and `$S` are clonable. (since v2.8)

  Clones an `AsymmetricPair` and its elements.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/1179b567c247a0b05aa590b9fe8800d855d11d5d/2.8/Pair.adept#L10-L15)