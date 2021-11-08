# AnyPtrType
`AnyPtrType` represents the type for runtime type information of pointer types.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `AnyPtrType` | 40 bytes | None | N/A |

#### Definition
```
struct AnyPtrType(struct AnyType, subtype *AnyType)
```
where [`AnyType`](AnyType-v2.5) is defined as 
```
struct AnyType (kind AnyTypeKind, name *ubyte, is_alias bool, size usize)
```

#### Fields
| Name | Overlaps `AnyType` | Type | Description |
|----|----|----|----|
| `kind` | y | [`AnyTypeKind`](AnyTypeKind-v2.5) | What kind of type (`AnyTypeKind::PTR`) |
| `name` | y | [`*ubyte`](ubyte-v2.5) | Human readable name of the type |
| `is_alias` | y | [`bool`](bool-v2.5) | Whether the type is an alias |
| `size` | y | [`usize`](usize-v2.5) | Size of the type in bytes |
| `subtype` |  | [`*AnyType`](AnyType-v2.5) | Type of subtype |

#### Overlap
All [`*AnyPtrType`](AnyPtrType-v2.5) values are also valid [`*AnyType`](AnyType-v2.5) values