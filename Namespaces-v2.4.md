# Namespaces
Namespaces can be used to group functionality under a common name
```
namespace my_namespace
```
```
namespace my_namespace {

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