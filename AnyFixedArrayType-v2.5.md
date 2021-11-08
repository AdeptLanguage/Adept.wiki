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
where [`AnyType`](AnyType-v2.5) is defined as 
```
struct AnyType (kind AnyTypeKind, name *ubyte, is_alias bool, size usize)
```

#### Fields
| Name | Overlaps `AnyType` | Type | Description |
|----|----|----|----|
| `kind` | y | [`AnyTypeKind`](AnyTypeKind-v2.5) | What kind of type (`AnyTypeKind::FIXED_ARRAY`) |
| `name` | y | [`*ubyte`](ubyte-v2.5) | Human readable name of the type |
| `is_alias` | y | [`bool`](bool-v2.5) | Whether the type is an alias |
| `size` | y | [`usize`](usize-v2.5) | Size of the whole type in bytes |
| `subtype` |  | [`*AnyType`](AnyType-v2.5) | Element type |
| `length` |  | [`usize`](usize-v2.5) | Number of elements |

#### Overlap
All [`*AnyFixedArrayType`](AnyFixedArrayType-v2.5) values are also valid [`*AnyType`](AnyType-v2.5) values