# Pair
`Pair` represents the type of a pair.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `Pair` | ? bytes | Scoped | [`2.4/Pair.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/a873f3bd71993e7587c4afd6ee3a031069999d0a/2.4/Pair.adept) |
| `AsymmetricPair` | ? bytes | Scoped | [`2.4/Pair.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/a873f3bd71993e7587c4afd6ee3a031069999d0a/2.4/Pair.adept) |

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
| `first` | [`$T`](Polymorph-v2.4) | First item |
| `second` | [`$T`](Polymorph-v2.4), [`$S`](Polymorph-v2.4) | Second item |

### Memory Management
Children are freed when they run out of scope.

### Functions
- `func pair(first, second $T) <$T> Pair`

  Constructs a `Pair`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a873f3bd71993e7587c4afd6ee3a031069999d0a/2.4/Pair.adept#L5-L10)

- `func asymmetricPair(first $T, second $S) <$T, $S> AsymmetricPair`

  Constructs a `AsymmetricPair`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a873f3bd71993e7587c4afd6ee3a031069999d0a/2.4/Pair.adept#L12-L17)
