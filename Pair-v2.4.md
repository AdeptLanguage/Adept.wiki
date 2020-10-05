# Pair
`Pair` represents the type of a pair.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `Pair` | ? bytes | Scoped | `2.4/Pair.adept` |

#### Definition
```
struct <$T> Pair (first, second $T)
```
where
```
$T is any valid type
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `first` | `$T` | First item |
| `second` | `$T` | Second item |

### Memory Management
Children are freed when they run out of scope.

### Functions
- `func pair(first, second $T) <$T> Pair`
- `func asymmetricPair(first $T, second $S) <$T, $S> AsymmetricPair`

