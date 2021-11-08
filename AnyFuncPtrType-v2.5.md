# AnyFuncPtrType
`AnyFuncPtrType` represents the type for runtime type information of function pointer types.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `AnyFuncPtrType` | 72 bytes | None | N/A |

#### Definition
```
struct AnyFuncPtrType (
    struct AnyType,
    
    args **AnyType,
    length usize,
    return_type *AnyType,
    is_vararg bool,
    is_stdcall bool
)
```
where [`AnyType`](AnyType-v2.5) is defined as 
```
struct AnyType (kind AnyTypeKind, name *ubyte, is_alias bool, size usize)
```

#### Fields
| Name | Overlaps `AnyType` | Type | Description |
|----|----|----|----|
| `kind` | y | [`AnyTypeKind`](AnyTypeKind-v2.5) | What kind of type (`AnyTypeKind::FUNC_PTR`) |
| `name` | y | [`*ubyte`](ubyte-v2.5) | Human readable name of the type |
| `is_alias` | y | [`bool`](bool-v2.5) | Whether the type is an alias |
| `size` | y | [`usize`](usize-v2.5) | Size of the type in bytes |
| `args` |  | [`**AnyType`](AnyType-v2.5) | Argument types |
| `length` |  | [`usize`](usize-v2.5) | Number of arguments |
| `return_type` |  | [`*AnyType`](AnyType-v2.5) | Return type |
| `is_vararg` |  | [`bool`](bool-v2.5) | Whether function type has C-style variadic arguments |
| `is_stdcall` |  | [`bool`](bool-v2.5) | Whether function type uses stdcall calling convention |

#### Overlap
All [`*AnyFuncPtrType`](AnyFuncPtrType-v2.5) values are also valid [`*AnyType`](AnyType-v2.5) values