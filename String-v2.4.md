# String
`String` represents the type of a string value.



### Specifications
| Type | Size | Possible Values | Memory Management Model | File |
|----|----|----|----|----|
| `String` | 32 bytes | All strings | Ownership | `2.4/String.adept` |

#### Definition
```
struct String (array *ubyte, length usize, capacity usize, ownership StringOwnership)
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `array` | `*ubyte` | Pointer to raw array of characters, not null-terminated |
| `length` | `usize` | Length of `array` in characters |
| `capacity` | `usize` | Capacity of `array` in characters |
| `ownership` | `Ownership` | Whether this string is responsible for freeing `array` |

#### Value Management Definitions
- `func __defer__(this *String) void`
- `func __pass__(string POD String) String`
- `func __assign__(this *String, other POD String) void`
- `func __access__(this *String, index usize) *ubyte`
- `func __equals__(lhs String, rhs String) bool`
- `func __not_equals__(lhs String, rhs String) bool`
- `func __add__(lhs String, rhs String) String`
- `func __add__(lhs String, rhs ubyte) String`
- `func __add__(lhs POD String, rhs $T~__primitive__) String`
- `func __multiply__(lhs String, times int) String`
- `func __modulus__(lhs POD String, rhs String) String`
- `func __modulus__(lhs POD String, rhs int) String`
- `func __modulus__(lhs POD String, rhs ptr) String`
- `func __modulus__(lhs POD String, rhs bool) String`
- `func __modulus__(lhs POD String, rhs $T~__primitive__) String`
- `func __less_than__(lhs String, rhs String) bool`
- `func __greater_than__(lhs String, rhs String) bool`
- `func __less_than_or_equal__(lhs String, rhs String) bool`
- `func __greater_than_or_equal__(lhs String, rhs String) bool`
- `func __array__(this *String) *ubyte`
- `func __length__(this *String) usize`

### String Literals
String literals are declared using double quotes.
```
food String = "Spaghetti"
```

### String vs *ubyte

### Memory Management


### String working as a String View

### Functions
- `func string(null_terminated *ubyte) String`
- `func stringConstant(null_terminated *ubyte) String`
- `func stringView(start *ubyte, length usize) String`
- `func stringTake(null_terminated *ubyte) String`
- `func stringTake(null_terminated *ubyte, capacity usize) String`
- `func contains(haystack String, needle String) bool`
- `func contains(haystack String, needle ubyte) bool`
- `func startsWith(string String, other POD String) bool`
- `func endsWith(string String, other POD String) bool`
- `func longestLength(string String) usize`
- `func count(string String, character ubyte) usize`
- `func count(string String, substring String) usize`
- `func uppercase(string String) String`
- `func lowercase(string String) String`
- `func trim(string String) String`
- `func toString(value POD String) String`

### Methods
- `func compare(this *String, other String) int`
- `func commit(this *String) String`
- `func donate(this *String) String`
- `func first(this *String, character ubyte) long`
- `func first(this *String, sub String) long`
- `func last(this *String, character ubyte) long`
- `func last(this *String, sub String) long`
- `func reverse(this *String) void`
- `func reversed(this *String) String`
- `func sub(this *String, a, n usize) String`
- `func segment(this *String, a, b usize) String`
- `func span(this *String, a, n usize) StringView`
- `func range(this *String, a, b usize) StringView`
- `func reduce(this *String, amount usize)`
- `func reduced(this *String, amount usize) String`
- `func reducedView(this *String, amount usize) StringView`
- `func decapitate(this *String, amount usize) void`
- `func decapitated(this *String, amount usize) String`
- `func decapitatedView(this *String, amount usize) StringView`
- `func remove(this *String, index usize) void`
- `func remove(this *String, a, n usize) void`
- `func removed(this *String, index usize) String`
- `func removed(this *String, a, n usize) String`
- `func omit(this *String, a, b usize) void`
- `func omitted(this *String, a, b usize) String`
- `func append(this *String, other String) void`
- `func append(this *String, other ubyte) void`
- `func append(this *String, other *ubyte) void`
- `func append(this *String, other $T~__primitive__) void`
- `func appendOnce(this *String, other String) void`
- `func prepend(this *String, other String) void`
- `func prependOnce(this *String, other String) void`
- `func clone(this *String) String`
- `func make(this *String) void`
- `func reference(this *String) String`
- `func replaceOnce(this *String, from ubyte, to String) String`
- `func replaceOnce(this *String, from, to String) String`
- `func replace(this *String, from ubyte, to String) String`
- `func replace(this *String, from, to String) String`
- `func equals(this *String, other POD String) bool`
- `func cstr(this *String) *ubyte`
- `func startsWith(this *String, other String) bool`
- `func endsWith(this *String, other String) bool`
- `func longestLength(this *String) usize`
- `func count(this *String, character ubyte) usize`
- `func count(this *String, substring String) usize`
- `func clear(this *String)`
- `func clean(this *String)`
- `func empty(this *String) bool`
- `func contains(this *String, needle String) bool`
- `func contains(this *String, needle ubyte) bool`
- `func uppercase(this *String) String`
- `func lowercase(this *String) String`
- `func trim(this *String) void`
- `func trimmed(this *String) String`
- `func trimmedView(this *String) StringView`
