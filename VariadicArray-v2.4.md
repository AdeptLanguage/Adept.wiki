# VariadicArray
`VariadicArray` represents the type of a variadic argument list.


### Specifications
| Type | Size | Possible Values | Memory Management Model | File |
|----|----|----|----|----|
| `VariadicArray` | 40-48 bytes | Array of arguments | None | `2.4/VariadicArray.adept` |

#### Definition
```
#if !variadic_array_use_typeinfo
    struct VariadicArray (items ptr, next ptr, bytes usize, length usize, index usize)
#else
    struct VariadicArray (items ptr, next ptr, bytes usize, length usize, index usize, types **AnyType)
#end
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `items` | `ptr` | Pointer to raw byte array |
| `next` | `ptr` | Pointer to next element |
| `bytes` | `usize` | Size of `items` buffer in bytes |
| `length` | `usize` | Number of arguments in `items` |
| `types` | `**AnyType` | Type information for each argument |

#### Value Management Definitions
- `func __variadic_array__(pointer ptr, bytes usize, length usize, _maybe_types ptr) VariadicArray`

### Memory Management
`VariadicArray` does not perform any memory management.
The `items` array points to a byte buffer on the stack, and all memory management of the contained values is up to the consumer of the `VariadicArray`.

### Conditionally Included Methods
```
#if variadic_array_use_typeinfo
```
- `func read(this *VariadicArray) Anything`
- `func getNextType(this *VariadicArray) *AnyType`
```
#if !variadic_array_use_typeinfo
```
- `func getNextType(this *VariadicArray) ptr = null`

### Methods
- `func hasNext(this *VariadicArray) bool`
- `func reset(this *VariadicArray) void`
- `func read(this *VariadicArray, out item *$T) void`
- `func readString(this *VariadicArray) String`
- `func readCString(this *VariadicArray) *ubyte`
- `func readPtr(this *VariadicArray) ptr`
- `func readBool(this *VariadicArray) bool`
- `func readByte(this *VariadicArray) byte`
- `func readUbyte(this *VariadicArray) ubyte`
- `func readShort(this *VariadicArray) short`
- `func readUshort(this *VariadicArray) ushort`
- `func readInt(this *VariadicArray) int`
- `func readUint(this *VariadicArray) uint`
- `func readLong(this *VariadicArray) long`
- `func readUlong(this *VariadicArray) ulong`
- `func readUsize(this *VariadicArray) usize`
- `func readFloat(this *VariadicArray) float`
- `func readDouble(this *VariadicArray) double`

### Settings
```
#default variadic_array_sanity_checks    true
#default variadic_array_use_typeinfo     __typeinfo__
```
