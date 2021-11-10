# Pair
`Pair` represents the type of a pair.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `Pair` | ? bytes | Scoped | [`2.5/Pair.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/Pair.adept) |
| `AsymmetricPair` | ? bytes | Scoped | [`2.5/Pair.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/Pair.adept) |

#### Definition
```
struct <$T> Pair (first, second $T)
struct <$T, $S> AsymmetricPair (first $T, second $S)
```
where
```
$T and $S are any valid type
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `first` | [`$T`](Polymorph-v2.5) | First item |
| `second` | [`$T`](Polymorph-v2.5), [`$S`](Polymorph-v2.5) | Second item |

### Memory Management
Children are freed when they run out of scope.

### Functions
- `func pair(first, second $T) <$T> Pair`

  Constructs a `Pair`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Pair.adept#L5-L10)

- `func asymmetricPair(first $T, second $S) <$T, $S> AsymmetricPair`

  Constructs an `AsymmetricPair`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Pair.adept#L12-L17)
