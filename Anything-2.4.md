# Anything
`Anything` represents the type of a value that can be anything at runtime.


### Specifications
| Type | Size | Possible Values | Memory Management Model | File |
|----|----|----|----|----|
| `Anything` | 32 bytes | Everything | Ownership | `2.4/Anything.adept` |

#### Definition
```
struct Anything (struct Any, ownership Ownership, defer_func func(ptr) void)
```
where `Any` is defined as
```
struct Any (type *AnyType, placeholder ulong)
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `type` | `*AnyType` | Pointer to type information |
| `placeholder` | `ulong` | 64-bits used either for value of primitive or for pointer to non-primitive |
| `ownership` | `Ownership` | Whether responsible for cleanup |
| `defer_func` | `func(ptr) void` | `__defer__` function of held value. Can be null. |

#### Value Management Definitions
- `func __defer__(this *Anything) void`

  Calls `this.defer_func` if it isn't [`null`](null-v2.4). Used to deconstruct objects that require it.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f19c70e8ea7566831ee3b092fd660fba125cfba5/2.4/Anything.adept#L55-L63)

- `func __assign__(this *Anything, other POD Anything) void`

  Transfers ownership of values with `this.ownership == Ownership::GIVEN`, otherwise assigns self to be a weak reference to the data of `other`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f19c70e8ea7566831ee3b092fd660fba125cfba5/2.4/Anything.adept#L92-L99)

- `func __pass__(anything POD Anything) Anything`

  Transfers ownership of values with `this.ownership == Ownership::GIVEN`, otherwise returns value with weak reference to data of passed value.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f19c70e8ea7566831ee3b092fd660fba125cfba5/2.4/Anything.adept#L102-L106)

### Memory Management
`Anything` values are automatically freed when they run out of scope and have ownership.

### Functions
- `func Anything(primitive $T~__primitive__) Anything`

  Constructs an `Anything` containing a primitive value
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f19c70e8ea7566831ee3b092fd660fba125cfba5/2.4/Anything.adept#L9-L16)

- `func Anything(pointer *$T) Anything`

  Constructs an `Anything` containing a pointer to a value
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f19c70e8ea7566831ee3b092fd660fba125cfba5/2.4/Anything.adept#L18-L25)

- `func Anything(thing POD $T) Anything`

  Constructs an `Anything` containing a new zero-initialized value of type `$T` and then assigns `thing` to new contained value
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f19c70e8ea7566831ee3b092fd660fba125cfba5/2.4/Anything.adept#L27-L35)

- `func AnythingFromAny(any Any) Anything`

  Constructs an `Anything` from an `Any` by weakly referencing the data referenced in the `Any`
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f19c70e8ea7566831ee3b092fd660fba125cfba5/2.4/Anything.adept#L37-L43)

- `func Anything(data ptr, type *AnyType, ownership Ownership, __defer__ func(ptr) void) Anything`

  Constructs an `Anything` from individual fields
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f19c70e8ea7566831ee3b092fd660fba125cfba5/2.4/Anything.adept#L45-L52)

### Methods
- `func set(this *Anything, object *$T, ownership Ownership) void`
- `func set(this *Anything, data ptr, type *AnyType, ownership Ownership, defer_func func(ptr) void) void`
- `func commit(this *Anything) Anything`
- `func donate(this *Anything) Anything`

### Notes
- This file requires runtime type information
