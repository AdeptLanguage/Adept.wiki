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
where `[`AnyType`](AnyType-v2.4) is defined as 
```
struct AnyType (kind AnyTypeKind, name *ubyte, is_alias bool, size usize)
```

#### Fields
| Name | Overlaps `AnyType` | Type | Description |
|----|----|----|----|
| `kind` | y | [`AnyTypeKind`](AnyTypeKind-v2.4) | What kind of type (`AnyTypeKind::STRUCT`) |
| `name` | y | [`*ubyte`](ubyte-v2.4) | Human readable name of the type |
| `is_alias` | y | [`bool`](bool-v2.4) | Whether the type is an alias |
| `size` | y | [`usize`](usize-v2.4) | Size of the type in bytes |
| `members` |  | [`**AnyType`](AnyType-v2.4) | Types of members |
| `length` |  | [`usize`](usize-v2.4) | Number of members |
| `offsets` |  | [`*usize`](usize-v2.4) | Offsets of members (in bytes) |
| `member_names` |  | [`**ubyte`](ubyte-2.4) | Names of members |
| `is_packed` |  | [`bool`](bool-v2.4) | Whether struct is packed |

#### Overlap
All [`*AnyStructType`](AnyStructType-v2.4) values are also valid [`*AnyType`](AnyType-v2.4) values