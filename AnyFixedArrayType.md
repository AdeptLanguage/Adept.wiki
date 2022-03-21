# AnyFixedArrayType
`AnyFixedArrayType` represents the type for runtime type information of fixed array types.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `AnyFixedArrayType` | 48 bytes | None | N/A |

#### Definition
```
struct AnyFixedArrayType (
    struct AnyType,
    
    subtype *AnyType, 
    length usize
)
```
where [`AnyType`](AnyType) is defined as 
```
struct AnyType (kind AnyTypeKind, name *ubyte, is_alias bool, size usize)
```

#### Fields
| Name | Overlaps `AnyType` | Type | Description |
|----|----|----|----|
| `kind` | y | [`AnyTypeKind`](AnyTypeKind) | What kind of type (`AnyTypeKind::FIXED_ARRAY`) |
| `name` | y | [`*ubyte`](ubyte) | Human readable name of the type |
| `is_alias` | y | [`bool`](bool) | Whether the type is an alias |
| `size` | y | [`usize`](usize) | Size of the whole type in bytes |
| `subtype` |  | [`*AnyType`](AnyType) | Element type |
| `length` |  | [`usize`](usize) | Number of elements |

#### Overlap
All [`*AnyFixedArrayType`](AnyFixedArrayType) values are also valid [`*AnyType`](AnyType) values