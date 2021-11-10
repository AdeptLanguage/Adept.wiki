# VariadicArray
`VariadicArray` represents the type of a variadic argument list.


### Specifications
| Type | Size | Possible Values | Memory Management Model | File |
|----|----|----|----|----|
| `VariadicArray` | 40-48 bytes | Array of arguments | None | [`2.5/VariadicArray.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept) |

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

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L48-L62)

- `func getNextType(this *VariadicArray) *AnyType`
  
  Returns the type of the next item in a variadic array. When `variadic_array_use_typeinfo` is [`false`](transcendent-value-false-v2.5), [`null`](null-v2.5) is returned.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L64-L66)

```
#if !variadic_array_use_typeinfo
```
- `func getNextType(this *VariadicArray) ptr = null`
 
  Returns the type of the next item in a variadic array. When `variadic_array_use_typeinfo` is [`false`](transcendent-value-false-v2.5), [`null`](null-v2.5) is returned.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L64-L66)


### Methods
- `func hasNext(this *VariadicArray) bool`

  Returns whether another item exists in the variadic array.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L38-L40)

- `func reset(this *VariadicArray) void`

  Resets a variadic array to read from the beginning.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L42-L45)

- `func read(this *VariadicArray, out item *$T) void`
  
    **NOTE: It is the callee's responsibility to ensure [`__defer__`](Intrinsic-Procedure-__defer__-v2.5) is called for values that need it**
  
  Reads the next value from a variadic array.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L71-L87)

- `func readString(this *VariadicArray) String`
  
  Reads the next value from a variadic array as a [`String`](String-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L89-L92)

- `func readCString(this *VariadicArray) *ubyte`

  Reads the next value from a variadic array as a c-string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L94-L97)

- `func readPtr(this *VariadicArray) ptr`

  Reads the next value from a variadic array as a pointer.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L99-L102)

- `func readBool(this *VariadicArray) bool`

  Reads the next value from a variadic array as a [`bool`](bool-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L104-L107)

- `func readByte(this *VariadicArray) byte`

  Reads the next value from a variadic array as a [`byte`](byte-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L109-L112)

- `func readUbyte(this *VariadicArray) ubyte`

  Reads the next value from a variadic array as a [`ubyte`](ubyte-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L114-L117)

- `func readShort(this *VariadicArray) short`

  Reads the next value from a variadic array as a [`short`](short-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L119-L122)

- `func readUshort(this *VariadicArray) ushort`

  Reads the next value from a variadic array as a [`ushort`](ushort-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L124-L127)

- `func readInt(this *VariadicArray) int`

  Reads the next value from a variadic array as an [`int`](int-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L129-L132)

- `func readUint(this *VariadicArray) uint`

  Reads the next value from a variadic array as a [`uint`](uint-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L134-L137)

- `func readLong(this *VariadicArray) long`

  Reads the next value from a variadic array as a [`long`](long-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L139-L142)

- `func readUlong(this *VariadicArray) ulong`

  Reads the next value from a variadic array as a [`ulong`](ulong-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L144-L147)

- `func readUsize(this *VariadicArray) usize`

  Reads the next value from a variadic array as a [`usize`](usize-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L149-L151)

- `func readFloat(this *VariadicArray) float`

  Reads the next value from a variadic array as a [`float`](float-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L153-L156)

- `func readDouble(this *VariadicArray) double`

  Reads the next value from a variadic array as a [`double`](double-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/VariadicArray.adept#L158-L161)


### Settings
```
#default variadic_array_sanity_checks    true
#default variadic_array_use_typeinfo     __typeinfo__
```
