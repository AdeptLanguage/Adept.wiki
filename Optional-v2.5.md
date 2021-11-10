# Optional
`Optional` represents the type of a value that might exist.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `Optional` | ? bytes | Scoped | [`2.5/Optional.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/Optional.adept) |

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
| `has` | [`bool`](bool-v2.5) | Whether a value exists |
| `value` | [`$T`](Polymorph-v2.5) | Wrapped value, only exists if `has` is true |

#### Value Management Definitions
- `verbatim func __defer__(this *<$T> Optional)`

### Memory Management
`optional.value` is freed at the end of the scope if `optional.has` is true.

### Functions
- `func none() <$T> Optional`

  Returns an empty optional. Should be used with [`~>`](Gives-Operator-v2.5) operator like `none() ~> <int> Optional`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/Optional.adept#L45-L49)

- `func some(contained POD $T) <$T> Optional`

  Returns an optional with a contained value. The contained value is copied byte for byte, so some values may need modifications before being given to this function.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/Optional.adept#L51-L56)


### Methods
- `func set(this *<$T> Optional, value POD $T) void`

  Sets an optional to a value. The value is copied byte for byte, so some values may need modifications before being given to this function.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/Optional.adept#L11-L15)

- `func get(this *<$T> Optional) $T`

  Gets the contained value of an optional.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/Optional.adept#L17-L26)

- `func getPointer(this *<$T> Optional) *$T`

  Gets a pointer to the contained value of an optional.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/Optional.adept#L28-L37)

- `func rid(this *<$T> Optional) void`

  Sets an optional to not contain anything.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/Optional.adept#L39-L43)


### Settings
```
#default optional_warn_no_value true
```
