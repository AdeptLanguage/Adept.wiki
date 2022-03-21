# Array
`Array` represents the type of an array.

### Specifications
| Type | Size | Possible Values | Memory Management Model | File |
|----|----|----|----|----|
| `Array` | 32 bytes | Arrays of a Single Type | None | [`2.6/Array.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.6/Array.adept) |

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
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/59030266ecb8f3f161e595adb59b755645f90a69/2.6/Array.adept#L26-L31)

### Methods
- `func get(this *<$T> Array, index usize) $T`

  Gets an item from an Array.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/59030266ecb8f3f161e595adb59b755645f90a69/2.6/Array.adept#L33-L46)

- `func getPointer(this *<$T> Array, index usize) *$T`

  Gets a pointer to an item in an Array.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/59030266ecb8f3f161e595adb59b755645f90a69/2.6/Array.adept#L48-L61)

- `func contains(this *<$T> Array, value $~T) bool`

  Returns whether an Array contains an item that is equal to `value`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/59030266ecb8f3f161e595adb59b755645f90a69/2.6/Array.adept#L63-L66)

- `func applyDefer(this *<$T> Array) void`

  Calls `__defer__` on every element of an array
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/59030266ecb8f3f161e595adb59b755645f90a69/2.6/Array.adept#L68-L70)

### Settings
```
#default array_bounds_checks true
#default array_error_with_type __typeinfo__
```

