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
| `array` | [`*ubyte`](ubyte-v2.4) | Pointer to raw array of characters, not null-terminated |
| `length` | [`usize`](usize-v2.4) | Length of `array` in characters |
| `capacity` | [`usize`](usize-v2.4) | Capacity of `array` in characters |
| `ownership` | [`StringOwnership`](StringOwnership-v2.4) | Whether this string is responsible for freeing `array` |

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
| *ubyte | String  |
|---------|---------|
| Null-Terminated       | NOT Null-Terminated       |
| Must be manually `free()`d or `delete`d | Automatically freed |
| No Standard Library Dependencies | Requires `2.4/String.adept` |
| Can only be string view for end of string | Can always be string view |
| Length is calculated | Length is stored |


### Memory Management
Strings are automatically freed when they run out of scope.
```
import basics

func main {
    name String = "Isaac".clone()
    
    // name is freed
}
```
In order to pass strings around to other scopes, you can use the `commit()` method. `my_string.commit()` gives up any ownership held by `my_string` and returns a copy with the original's ownership:
```
import basics

func main {
    outlives String
    
    if true {
        shortlived String = "Apple".clone()
        
        // Transfer ownership to 'outlives'
        // 'outlives' now is equal to 'shortlived', but has taken ownership away from it
        outlives = shortlived.commit()
    }
    
    // outlives is freed
}
```

#### String Scoping Rules:
- Strings are freed when they go out of scope
- Strings are freed when inside a value that goes out of scope
- Strings can transfer scopes using `new_scoped_string = old_scoped_string.commit()`
- Strings can force themselves to own a String using `must_own_a_string.make()`
- Strings are freed when they are returned and never assigned
- Strings reference the data of other Strings when assigned to them
- Strings can be cloned using `original.clone()`
- Strings can point to specific parts of other Strings
- Variables/Parameters marked as `POD` will not have `__pass__` and `__defer__` calls automatically made
- When `add()`ed to things like `List`, a reference will be used by default
- To commit ownership of a string to a list, you must use `list.add(string.commit())`

### String working as a String View
One special things about `String`, is that it can be used both as a regular string and as a string view. The methods `span` and `range` return a `StringView` (which is an alias for `String`), where as methods `sub` and `segment` return a newly allocated `String`.
```
import basics

func main {
    original String = "Hello World".clone()
    
    view String = original.span(0, 5)
    copy String = original.sub(0, 5)
    
    print(view)
    print(copy)

    original[0] = 'Y'ub
    
    print(view)
    print(copy)
}
```
```
Hello
Hello
Yello
Hello
```

### Functions
- `func string(null_terminated *ubyte) String`
- `func string(array *ubyte, length usize) String`
- `func stringConstant(null_terminated *ubyte) String`
- `func stringView(null_terminated *ubyte) String`
- `func stringView(array *ubyte, length usize) String`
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

### Settings
```
#default log_string_deletion false
```
