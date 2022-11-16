# String
`String` represents the type of a string value.



### Specifications
| Type | Size | Possible Values | Memory Management Model | File |
|----|----|----|----|----|
| `String` | 32 bytes | All strings | Ownership | [`2.7/String.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept) |
| `StringView` | ^ | ^ | ^ | ^ |

#### Definition
```
record String (array *ubyte, length usize, capacity usize, ownership StringOwnership)

alias StringView = String
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `array` | [`*ubyte`](ubyte) | Pointer to raw array of characters, not null-terminated |
| `length` | [`usize`](usize) | Length of `array` in characters |
| `capacity` | [`usize`](usize) | Capacity of `array` in characters |
| `ownership` | [`StringOwnership`](StringOwnership) | Whether this string is responsible for freeing `array` |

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
| No Standard Library Dependencies | Requires `2.7/String.adept` |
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
- `func String(null_terminated *ubyte) String`

  Creates a `String` value from a null-terminated string. The returned value will have ownership of a copy of the string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L772-L781)

- `func String(array *ubyte, length usize) String`

  Creates a `String` value from a character array. The returned value will have ownership of a copy of the string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L783-L790)

- `func StringView(null_terminated *ubyte) String`

  Creates a `String` value from a null-terminated string. The returned value will be a view of the memory supplied.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L792-L794)

- `func StringView(array *ubyte, length usize) String`

  Creates a `String` value from a character array. The returned value will be a view of the memory supplied.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L796-L798)

- `func stringConstant(null_terminated *ubyte) String`

  Creates a `String` value from a null-terminated string. The returned value will reference the memory supplied.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L772-L781)

- `func stringTake(null_terminated *ubyte) String`

  Creates a `String` value from a null-terminated string and takes ownership of freeing the supplied string. The returned value will have ownership of the memory supplied.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L802-L811)

- `func stringTake(null_terminated *ubyte, capacity usize) String`

  Creates a `String` value from a null-terminated string and takes ownership of freeing the supplied string. The returned value will have ownership of the memory supplied.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L813-L820)

- `func contains(haystack String, needle String) bool`

  Returns whether a string is contained within another string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L951-L958)

- `func contains(haystack String, needle ubyte) bool`

  Returns whether a string contains a certain character.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L968-L974)

- `func startsWith(string String, other POD String) bool`

  Returns whether a string starts with the contents of another string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L976-L983)

- `func endsWith(string String, other POD String) bool`

  Returns whether a string ends with the contents of another string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L985-L992)

- `func longestLength(string String) usize`

  Returns the longest line length in a string. Lines are separated by `'\n'` characters.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L994-L1000)

- `func count(string String, character ubyte) usize`

  Returns the number of occurrences of a certain character within a string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L1002-L1008)

- `func count(string String, substring String) usize`

  Returns the number of occurrences of a substring within a string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L1010-L1016)

- `func uppercase(string String) String`

  Returns an uppercased copy of a string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L1018-L1024)

- `func lowercase(string String) String`

  Returns a lowercased copy of a string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L1026-L1032)

- `func trim(string String) String`

  Returns a trimmed copy of a string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L1034-L1040)

- `func toString(value POD String) String`

  Identity function that returns the supplied string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L1125-L1127)


### Methods
- `func compare(this *String, other String) int`

  Compares two strings.
  - Returns `-1` if `this` should come first alphabetically.
  - Returns ` 1` if `this` should come second alphabetically.
  - Returns ` 0` if `this` is equal to `other`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L298-L306)

- `func commit(this *String) String`

  Changes the ownership of a `String` to be `StringOwnership::REFERENCE`. If the `String` previously had ownership, then a `String` value will be returned with `StringOwnership::GIVEN`, otherwise the original `String` will be returned. This method is used for transferring ownership of internal data of `String` values to other `String` values.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L100-L111)

- `func donate(this *String) String`

  If the `String` has ownership, then the subject's ownership will be changed to `StringOwnership::DONOR` and a `String` value will be returned with `StringOwnership::GIVEN`, otherwise the original `String` will be returned. This method is used for transferring ownership of internal data of `String` values to other `String` values. If ownership was transferred, then the subject value will be completely invalidated and will be unable to be used afterwards.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L113-L129)

- `func give() String`

  Like `commit()`, except requires ownership. Not having ownership will cause a runtime error.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L131-L145)

- `func first(this *String, character ubyte) long`

  Returns the index of the first occurrence of a character within a string. Returns `-1` if none exists.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L308-L317)

- `func first(this *String, sub String) long`

  Returns the index of the first occurrence of a substring within a string. Returns `-1` if none exists.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L319-L333)

- `func last(this *String, character ubyte) long`

  Returns the index of the last occurrence of a character within a string. Returns `-1` if none exists.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L335-L346)

- `func last(this *String, sub String) long`

  Returns the index of the last occurrence of a substring within a string. Returns `-1` if none exists.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L348-L362)

- `func reverse(this *String) void`

  Reverses a string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L364-L374)

- `func reversed(this *String) String`

  Returns a reversed copy of a string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L376-L388)

- `func sub(this *String, a, n usize) String`

  Returns a copy of a section of a string, starting at `a` and going on for `n` characters.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L390-L397)

- `func segment(this *String, a, b usize) String`

  Returns a copy of a section of a string, starting at `a` and ending at `b` characters.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L399-L406)

- `func span(this *String, a, n usize) StringView`

  Returns a view of a section of a string, starting at `a` and going on for `n` characters.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L408-L414)

- `func range(this *String, a, b usize) StringView`

  Returns a view of a section of a string, starting at `a` and ending at `b` characters.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L416-L422)

- `func reduce(this *String, amount usize) void`

  Removes the last `amount` characters from a string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L424-L430)

- `func reduced(this *String, amount usize) String`

  Returns a copy of a string with the last `amount` characters removed.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L432-L447)

- `func reducedView(this *String, amount usize) StringView`

  Returns a view of a string with the last `amount` characters removed.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L449-L462)

- `func decapitate(this *String, amount usize) void`

  Removes the first `amount` characters from a string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L464-L479)

- `func decapitated(this *String, amount usize) String`

  Returns a copy of a string with the first `amount` characters removed.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L481-L496)

- `func decapitatedView(this *String, amount usize) StringView`

  Returns a view of a string with the first `amount` characters removed.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L498-L511)

- `func remove(this *String, index usize) void`

  Removes a character from a string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L513-L519)

- `func remove(this *String, a, n usize) void`

  Removes a section of characters from a string starting at `a` and going on for `n` characters.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L521-L546)

- `func removed(this *String, index usize) String`

  Returns a copy of a string with a character removed.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L548-L554)

- `func removed(this *String, a, n usize) String`

  Returns a copy of a string with a section of characters removed starting at `a` and going on for `n` characters.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L556-L562)

- `func omit(this *String, a, b usize) void`

  Removes a section of characters from a string starting at `a` and ending at `b` characters.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L564-L570)

- `func omitted(this *String, a, b usize) String`

  Returns a copy of a string with a section of characters removed starting at `a` and ending at `b` characters.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L572-L578)

- `func append(this *String, other String) void`

  Appends a string to another string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L580-L602)

- `func append(this *String, other ubyte) void`

  Appends a character to a string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L604-L606)

- `func append(this *String, other *ubyte) void`

  Appends a c-string to a string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L608-L610)

- `func append(this *String, other $T~__primitive__) void`

  Converts a primitive value to string and appends it to a string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L612-L614)

- `func appendOnce(this *String, other String) void`

  Appends a string to a string if the string doesn't already end with it.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L616-L623)

- `func prepend(this *String, other String) void`

  Prepends a string to another string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L625-L647)

- `func prependOnce(this *String, other String) void`

  Prepends a string to another string if the string doesn't already start with it.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L649-L656)

- `func clone(this *String) String`

  Returns a copy of a string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L147-L158)

- `func make(this *String) void`

  If a string doesn't have ownership, a copy will be made so that it does.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L658-L666)

- `func reference(this *String) String`

  Returns a string that references the internal data of another string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L680-L686)

- `func replaceOnce(this *String, from ubyte, to String) String`

  Replaces the first occurrence of `from` with `to` in a string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L688-L701)

- `func replaceOnce(this *String, from, to String) String`

  Replaces the first occurrence of `from` with `to` in a string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L703-L717)

- `func replace(this *String, from ubyte, to String) String`

  Replaces all occurrences of `from` with `to` in a string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L719-L738)

- `func replace(this *String, from, to String) String`

  Replaces all occurrences of `from` with `to` in a string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L740-L760)

- `func equals(this *String, other POD String) bool`

  Returns whether two strings are equal.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L1200-L1208)

- `func cstr(this *String) *ubyte`

  Returns a heap-allocated c-string with the contents of a string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L762-L770)

- `func startsWith(this *String, other String) bool`

  Returns whether a string starts with the contents of another string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L824-L841)

- `func endsWith(this *String, other String) bool`

  Returns whether a string ends with the contents of another string.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L843-L860)

- `func longestLength(this *String) usize`

  Returns the longest line length in a string. Lines are separated by `'\n'` characters.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L862-L882)

- `func count(this *String, character ubyte) usize`

  Returns the number of occurrences of a certain character within a string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L884-L898)

- `func count(this *String, substring String) usize`
  
  Returns the number of occurrences of a substring within a string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L900-L919)

- `func clear(this *String)`

  Sets a string's length to zero.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L921-L927)

- `func clean(this *String)`

  Deletes the internal contents of a string if it has ownership, and then zero-initializes the string so that it's a fresh untouched string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L929-L932)

- `func empty(this *String) bool`

  Returns whether a string's `length` is zero.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L934-L940)

- `func contains(this *String, needle String) bool`

  Returns whether a string is contained within another string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L942-L949)
  
- `func contains(this *String, needle ubyte) bool`

  Returns whether a string contains a certain character.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L960-L966)
  
- `func uppercase(this *String) String`

  Returns an uppercased copy of a string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L1042-L1054)
  
- `func lowercase(this *String) String`

  Returns an lowercased copy of a string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L1056-L1068)
  
- `func trim(this *String) void`

  Modifies a string to remove leading and trailing whitespace.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L1070-L1089)
  
- `func trimmed(this *String) String`

  Returns a copy of a string with leading and trailing whitespace removed.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L1091-L1106)
  
- `func trimmedView(this *String) StringView`

  Returns a view of a string with leading and trailing whitespace removed.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/String.adept#L1108-L1123)
  
### Settings
```
#default String_log_deletion false
#default String_error_on_donor_usage true
#default String_include_deprecated_modulus_formatting true
#default String_include_deprecated_equals true
```
