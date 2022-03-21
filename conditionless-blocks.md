# Condition-less Blocks
Condition-less blocks can be used to group statements together and have temporary scopes
```
{
    // ...
}
```

### Example
```
import basics

func main {
    {
        x int = 9
        print(x / 2)
    }

    {
        x double = 9.0
        print(x / 2)
    }
}
```
