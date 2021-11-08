# Sizeof Type
[`sizeof`](Sizeof-v2.5) can be used to get the size of type in bytes.
```
sizeof Type
```

### Result Type
The resulting value will be a [`usize`](usize-v2.5) that is the size of the type in bytes.

### Usage Example
```
import basics

func main {
    heap_integer_value *int = malloc(sizeof int)
    defer free(heap_integer_value)
    
    *heap_integer_value = 10
    printf("heap_integer_value = %d\n", *heap_integer_value)
}
```