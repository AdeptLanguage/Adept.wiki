# List
`List` represents the type of a list.


### Specifications
| Type | Size | Possible Values | Memory Management Model | File |
|----|----|----|----|----|
| `List` | 32 bytes | Lists of a Single Type | Ownership | `2.4/List.adept` |

#### Definition
```
struct <$T> List (items *$T, length, capacity usize, ownership Ownership)
```
where
```
$T is any valid type
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `items` | `*$T` | Pointer to raw array of items |
| `length` | `usize` | Length of `items` in units |
| `capacity` | `usize` | Capacity of `items` in units |
| `ownership` | `Ownership` | Whether this list is responsible for freeing `items` |

#### Value Management Definitions
- `func __defer__(this *<$T> List)`
- `func __pass__(list POD <$T> List) <$T> List`
- `func __array__(this *<$T> List) *$T`
- `func __length__(this *<$T> List) usize`
- `func __access__(this *<$T> List, index usize) *$T`
- `func __assign__(this *<$T> List, other POD <$T> List)`
- `implicit func __as__(initializer <$T> InitializerList) <$T> List`
- `implicit func __as__(initializer <long> InitializerList) <int> List`
- `implicit func __as__(initializer <double> InitializerList) <float> List`

### List Literals
Lists can be created from initializer lists:
```
food <String> List = {"Spaghetti", "Pizza", "Garlic Bread"}

board <<int> List> List = {
    {0, 0, 0, 0} as <int> List,
    {0, 0, 0, 0},
    {0, 0, 0, 0},
    {0, 0, 0, 0}
}
```

### Memory Management
Lists are automatically freed when they run out of scope.
```
import basics

func main {
    names <String>
    names.add("Isaac")
    names.add("Andy")
    names.add("Zack")
    names.add("Ellie")
    
    // names is freed
}
```
In order to pass lists around to other scopes, you can use the `commit()` method. `my_list.commit()` gives up any ownership held by `my_list` and returns a copy with the original's ownership:
```
import basics

func main {
    outlives <String> List = getList()
    
    // outlives is freed
}

func getList() <String> List {
    shortlived_list <String> List
    shortlived_list.add("Apples")
    shortlived_list.add("Bananas")
    shortlived_list.add("Oranges")
    
    return shortlived_list.commit() // Transfer ownership
}
```

#### List Scoping Rules:
- Lists are freed when they go out of scope
- Lists are freed when inside a value that goes out of scope
- Lists can transfer scopes using `new_scoped_list = old_scoped_list.commit()`
- Lists are freed when they are returned and never assigned
- Lists reference the data of other Lists when assigned to them
- Lists can point to specific parts of other Lists
- Variables/Parameters marked as `POD` will not have `__pass__` and `__defer__` calls automatically made
- When `add()`ed to things like other `List`s, a reference will be used by default
- To commit ownership of a list to another `List`, you must use `list_of_lists.add(list.commit())`

### Functions
- `func list(items *$T, length usize, ownership Ownership = Ownership::REFERENCE) <$T> List`
- `func list(items *$T, length, capacity usize, ownership Ownership = Ownership::REFERENCE) <$T> List`

### Methods
- `func add(this *<$T> List, item POD $~T) void`
- `func add(this *<$T> List) *$T`
- `func insert(this *<$T> List, index usize) *$T`
- `func append(this *<$T> List, item POD $~T) void`
- `func prepend(this *<$T> List, item POD $~T)`
- `func remove(this *<$T> List, index usize) void`
- `func reserve(this *<$T> List, count usize) void`
- `func get(this *<$T> List, index usize) $T`
- `func getPointer(this *<$T> List, index usize) *$T`
- `func clear(this *<$T> List)`
- `func empty(this *<$T> List) bool`
- `func commit(this *<$T> List) <$T> List`
- `func reverse(this *<$T> List) void`
- `func reduce(this *<$T> List) void`
- `func reduce(this *<$T> List, amount usize) void`
- `func first(this *<$T> List) *$T`
- `func last(this *<$T> List) *$T`
- `func donate(this *<$T> List) <$T> List`
- `func contains(this *<$T> List, value $~T) bool`
- `func map(this *<$T> List, function func($~T) $S) <$S> List`

### Settings
```
#default list_bounds_checks       true
#default list_error_with_type     __typeinfo__
#default list_ownership_checks    true
#default list_disable_safety      false
#default list_preparation_checks  false
#default list_experimental        false
#default list_warn_experimental   true
```

