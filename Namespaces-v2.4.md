# Namespaces
Namespaces can be used to group functionality under a common name
```
namespace my_namespace
```
```
namespace my_namespace {

}
```

A scope can optionally be provided by using `{ /* ... */ }`. If none is provided, then the namespace will contain everything until the end of the file or until another namespace is created.

### Utilizing Namespaces
In order to access symbols defined within a namespace, you can use either
```
my_namespace\my_symbol
```
or
```
my_namespace:my_symbol
```

### Usage Example
```
import basics

namespace quickmath {
    func sum(a, b int) int {
        return a + b
    }
}

func main {
    printf(“21 = %d\n“, quickmath\sum(8, 13))
    printf(“42 = %d\n”, quickmath:sum(19, 23))
}
```

### Incorporating Namespaces
Namespaces can be incorporated with `using namespace my_namespace`. After a namespace is incorporated, its name is not required for the rest of the file
```
import basics

namespace cool {
    func greet(name String) {
        print(“Hello “ + name)
    }
}

using namespace cool

func main {
    // Without ‘using namespace cool’, we would have to do ‘cool\greet(“Isaac”)‘
    greet(“Isaac”)
}
```
The resolution of symbols accessed indirectly will be resolved to the first match of the following:
- Unnamespaced Name
- 1st “Used” Namespaced Name
- 2nd “Used” Namespaced Name
- Nth “Used” Namespaced Name

### Nested namespaces
Namespaces can be nested by using the name of a namespace within the name of another namespace
```
namespace math\quickmath\addition {
    func sum(a, b int) int {
        return a + b
    }
}

func main {
    printf(“3 = %d\n”, math\quickmath\addition\sum(1, 2))
}
```

### Explicit Namespacing
Symbols can be contained in a namespace even when they aren’t inside a namespace’s scope. In order to achieve this, you can use the full namespaced name when declaring the symbol.
```
import basics

func quickmath\sum(a, b int) int {
    return a + b
}

func main {
    print(“5 = %d\n”, quickmath\sum(2, 3))
}
```
Symbols declared like this are treated the same as symbols declared within the scope of a namespace. Features such as `using namespace` still work as expected.
```
import basics

func quickmath\sum(a, b int) int {
    return a + b
}

using namespace quickmath

func main {
    print(“7 = %d\n”, sum(3, 4))
}
```

