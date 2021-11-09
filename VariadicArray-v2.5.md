# VariadicArray
`VariadicArray` represents the type of a variadic argument list.


### Specifications
| Type | Size | Possible Values | Memory Management Model | File |
|----|----|----|----|----|
| `VariadicArray` | 40-48 bytes | Array of arguments | None | [`2.5/VariadicArray.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept) |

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
  
  **NOTE: It is the callee's responsibility to ensure [`__defer__`](Intrinsic-Procedure-__defer__-v2.5) is called for values that need it. The returned `Anything` has `Ownership::REFERENCE`, and so does not handle this.**
  
  Reads the next item from a variadic array and returns an [`Anything`](Anything-v2.5) that references it.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L47-L61)

- `func getNextType(this *VariadicArray) *AnyType`
  
  Returns the type of the next item in a variadic array. When `variadic_array_use_typeinfo` is [`false`](transcendent-value-false-v2.5), [`null`](null-v2.5) is returned.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L63-L65)

```
#if !variadic_array_use_typeinfo
```
- `func getNextType(this *VariadicArray) ptr = null`
 
  Returns the type of the next item in a variadic array. When `variadic_array_use_typeinfo` is [`false`](transcendent-value-false-v2.5), [`null`](null-v2.5) is returned.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L67)


### Methods
- `func hasNext(this *VariadicArray) bool`

  Returns whether another item exists in the variadic array.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L37-L39)

- `func reset(this *VariadicArray) void`

  Resets a variadic array to read from the beginning.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L41-L44)

- `func read(this *VariadicArray, out item *$T) void`
  
    **NOTE: It is the callee's responsibility to ensure [`__defer__`](Intrinsic-Procedure-__defer__-v2.5) is called for values that need it**
  
  Reads the next value from a variadic array.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L70-L86)

- `func readString(this *VariadicArray) String`
  
  Reads the next value from a variadic array as a [`String`](String-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L88-L91)

- `func readCString(this *VariadicArray) *ubyte`

  Reads the next value from a variadic array as a c-string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L93-L96)

- `func readPtr(this *VariadicArray) ptr`

  Reads the next value from a variadic array as a pointer.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L98-L101)

- `func readBool(this *VariadicArray) bool`

  Reads the next value from a variadic array as a [`bool`](bool-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L103-L106)

- `func readByte(this *VariadicArray) byte`

  Reads the next value from a variadic array as a [`byte`](byte-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L108-L111)

- `func readUbyte(this *VariadicArray) ubyte`

  Reads the next value from a variadic array as a [`ubyte`](ubyte-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L113-L116)

- `func readShort(this *VariadicArray) short`

  Reads the next value from a variadic array as a [`short`](short-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L118-L121)

- `func readUshort(this *VariadicArray) ushort`

  Reads the next value from a variadic array as a [`ushort`](ushort-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L123-L126)

- `func readInt(this *VariadicArray) int`

  Reads the next value from a variadic array as an [`int`](int-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L128-L131)

- `func readUint(this *VariadicArray) uint`

  Reads the next value from a variadic array as a [`uint`](uint-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L133-L136)

- `func readLong(this *VariadicArray) long`

  Reads the next value from a variadic array as a [`long`](long-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L138-L141)

- `func readUlong(this *VariadicArray) ulong`

  Reads the next value from a variadic array as a [`ulong`](ulong-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L143-L146)

- `func readUsize(this *VariadicArray) usize`

  Reads the next value from a variadic array as a [`usize`](usize-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L148-L150)

- `func readFloat(this *VariadicArray) float`

  Reads the next value from a variadic array as a [`float`](float-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L152-L155)

- `func readDouble(this *VariadicArray) double`

  Reads the next value from a variadic array as a [`double`](double-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/VariadicArray.adept#L157-L160)


### Settings
```
#default variadic_array_sanity_checks    true
#default variadic_array_use_typeinfo     __typeinfo__
```
