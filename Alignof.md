# Alignof Type
`alignof` can be used to get the minimum alignment of type in bytes.
```
alignof Type
```

### Result Type
The resulting value will be a [`usize`](usize) that is the minimum alignment of the type in bytes.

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