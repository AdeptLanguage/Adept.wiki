# Optional
`Optional` represents the type that of a value that might exist.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `Optional` | ? bytes | Scoped | `2.4/Optional.adept` |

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
| `has` | `bool` | Whether a value exists |
| `value` | `$T` | Wrapped value, only exists if `has` is true |

#### Value Management Definitions
- `verbatim func __defer__(this *<$T> Optional)`

### Memory Management
`optional.value` is freed at the end of the scope if `optional.has` is true.

### Methods
- `func set(this *<$T> Optional, value POD $T) void`
- `func get(this *<$T> Optional) $T`
- `func getPointer(this *<$T> Optional) *$T`
- `func rid(this *<$T> Optional) void`


### Settings
```
#default optional_warn_no_value true
```
