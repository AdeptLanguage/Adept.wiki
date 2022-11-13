# Array
`Array` represents the type of an array.

### Specifications
| Type | Size | Possible Values | Memory Management Model | File |
|----|----|----|----|----|
| `Array` | 32 bytes | Arrays of a Single Type | None | [`2.8/Array.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.8/Array.adept) |

#### Definition
```
struct <$T> Array (items *$T, length usize)
```
where
```
$T is any valid type
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `items` | [`*$T`](Polymorph) | Pointer to raw array of items |
| `length` | [`usize`](usize) | Length of `items` in units |

#### Overloads
- `func __array__(this *<$T> Array) *$T`
- `func __length__(this *<$T> Array) usize`
- `func __access__(this *<$T> Array, index usize) *$T`
- `implicit func __as__(initializer <$T> InitializerList) <$T> Array`
- `implicit func __as__(initializer <long> InitializerList) <int> Array`
- `implicit func __as__(initializer <double> InitializerList) <float> Array`

### Array Literals
Arrays can be created from [initializer lists](InitializerList-literal):
```
food <String> Array = {"Spaghetti", "Pizza", "Garlic Bread"}

board <<int> List> Array = {
    {0, 0, 0, 0} as <int> Array,
    {0, 0, 0, 0},
    {0, 0, 0, 0},
    {0, 0, 0, 0}
}
```

### Memory Management
Arrays have no memory management. The programmer is responsible for managing the memory that the array references.

### Functions
- `func array(items *$T, length usize) <$T> Array`

  Constructs an Array.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.8/Array.adept#L1)

### Methods
- `func get(this *<$T> Array, index usize) $T`

  Gets an item from an Array.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Array.adept#L21-L30)

- `func getPointer(this *<$T> Array, index usize) *$T`

  Gets a pointer to an item in an Array.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Array.adept#L32-L41)

- `func contains(this *<$T> Array, value $~T) bool`

  Returns whether an Array contains an item that is equal to `value`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Array.adept#L43-L46)

- `func applyDefer(this *<$T> Array) void`

  Calls `__defer__` on every element of an array
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Array.adept#L48-L50)

### Settings
```
#default array_bounds_checks true
#default array_error_with_type __typeinfo__
```

