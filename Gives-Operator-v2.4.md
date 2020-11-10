# ~> Operator
The `~>` operator can be used after a [call](Calls-v2.4) to specify the return type. This is used when multiple functions have the same name and arguments, but have different return types.

```
import basics

func getMessage() String {
    return "Hello World!"
}

func getMessage() *ubyte {
    return 'Bye World!'
}

func main {
    printf("%S\n%s\n", getMessage() ~> String, getMessage() ~> *ubyte)
}
```

### Common Usage
The most common usage of the `~>` operator, is when manually invoking the special function [`__as__`](Intrinsic-Procedure-__as__-v2.4).
```
__as__(from) ~> ToType
```
See [user-defined casts](User-Defined-Casts-v2.4) for more information