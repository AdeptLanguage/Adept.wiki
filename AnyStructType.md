# AnyStructType
`AnyStructType` represents the type for runtime type information of struct types.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `AnyStructType` | 72 bytes | None | N/A |

#### Definition
```
struct AnyStructType (
    struct AnyType,

    members      **AnyType,
    length       usize,
    offsets      *usize,
    member_names **ubyte,
    is_packed    bool
)
```
where [`AnyType`](AnyType) is defined as 
```
struct AnyType (kind AnyTypeKind, name *ubyte, is_alias bool, size usize)
```

#### Fields
| Name | Overlaps `AnyType` | Type | Description |
|----|----|----|----|
| `kind` | y | [`AnyTypeKind`](AnyTypeKind) | What kind of type (`AnyTypeKind::STRUCT`) |
| `name` | y | [`*ubyte`](ubyte) | Human readable name of the type |
| `is_alias` | y | [`bool`](bool) | Whether the type is an alias |
| `size` | y | [`usize`](usize) | Size of the type in bytes |
| `members` |  | [`**AnyType`](AnyType) | Types of members |
| `length` |  | [`usize`](usize) | Number of members |
| `offsets` |  | [`*usize`](usize) | Offsets of members (in bytes) |
| `member_names` |  | [`**ubyte`](ubyte) | Names of members |
| `is_packed` |  | [`bool`](bool) | Whether struct is packed |

#### Overlap
All [`*AnyStructType`](AnyStructType) values are also valid [`*AnyType`](AnyType) values