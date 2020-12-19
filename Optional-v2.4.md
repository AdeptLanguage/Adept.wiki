# Optional
`Optional` represents the type that of a value that might exist.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `Optional` | ? bytes | Scoped | [`2.4/Optional.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/a873f3bd71993e7587c4afd6ee3a031069999d0a/2.4/Optional.adept) |

#### Definition
```
struct <$T> Optional (value $T, has bool)
```
where
```
$T is any valid type
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `has` | [`bool`](bool-v2.4) | Whether a value exists |
| `value` | [`$T`](Polymorph-v2.4) | Wrapped value, only exists if `has` is true |

#### Value Management Definitions
- `verbatim func __defer__(this *<$T> Optional)`

### Memory Management
`optional.value` is freed at the end of the scope if `optional.has` is true.

### Functions
- `func none() <$T> Optional`

  Returns an empty optional. Should be used with [`~>`](Gives-Operator-v2.4) operator like `none() ~> <int> Optional`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a873f3bd71993e7587c4afd6ee3a031069999d0a/2.4/Optional.adept#L44-L48)

- `func some(contained POD $T) <$T> Optional`

  Returns an optional with a contained value. The contained value is copied byte for byte, so some values may need modifications before being given to this function.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a873f3bd71993e7587c4afd6ee3a031069999d0a/2.4/Optional.adept#L50-L55)


### Methods
- `func set(this *<$T> Optional, value POD $T) void`

  Sets an optional to a value. The value is copied byte for byte, so some values may need modifications before being given to this function.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a873f3bd71993e7587c4afd6ee3a031069999d0a/2.4/Optional.adept#L10-L14)

- `func get(this *<$T> Optional) $T`

  Gets the contained value of an optional.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a873f3bd71993e7587c4afd6ee3a031069999d0a/2.4/Optional.adept#L16-L25)

- `func getPointer(this *<$T> Optional) *$T`

  Gets a pointer to the contained value of an optional.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a873f3bd71993e7587c4afd6ee3a031069999d0a/2.4/Optional.adept#L27-L36)

- `func rid(this *<$T> Optional) void`

  Sets an optional to not contain anything.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a873f3bd71993e7587c4afd6ee3a031069999d0a/2.4/Optional.adept#L38-L42)


### Settings
```
#default optional_warn_no_value true
```
