# Statement Scope
Statement scope is an invisible [scope](Scope-Rules-v2.5) that surrounds every statement

The primary way that statement scope impacts the program, is by ensuring that dropped temporary values are properly cleaned up.

```
import basics

func main {
    // We are ignoring the returned String, which requires deconstruction
    // This destruction is taken care of by the invisible statement scope
    getName()
}

func getName() String {
    return "Isaac".clone()
}
```