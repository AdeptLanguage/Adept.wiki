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
- `func __assign__(this *Anything, other POD Anything) void`
- `func __pass__(anything POD Anything) Anything`

### Memory Management
`Anything` values are automatically freed when they run out of scope and have ownership.

### Functions
- `func Anything(primitive $T~__primitive__) Anything`
- `func Anything(pointer *$T) Anything`
- `func Anything(thing POD $T) Anything`
- `func AnythingFromAny(any Any) Anything`
- `func Anything(data ptr, type *AnyType, ownership Ownership, __defer__ func(ptr) void) Anything`

### Methods
- `func set(this *Anything, object *$T, ownership Ownership) void`
- `func set(this *Anything, data ptr, type *AnyType, ownership Ownership, defer_func func(ptr) void) void`
- `func commit(this *Anything) Anything`
- `func donate(this *Anything) Anything`

### Notes
- This file requires runtime type information
