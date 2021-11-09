# Alignof Type
`alignof` can be used to get the minimum alignment of type in bytes.
```
alignof Type
```

### Result Type
The resulting value will be a [`usize`](usize-v2.5) that is the size of the type in bytes.

### Usage Example
```
import basics

func main {
    printf("Alignment of String is %zu bytes\n", alignof String)
}
```
```
Alignment of String 8 bytes
```