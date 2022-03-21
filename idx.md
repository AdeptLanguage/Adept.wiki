# Idx
[`idx`](idx) is a variable created by the compiler, which is a mutable reference to the current iteration index within [`repeat`](Repeat-Statement) and [`each-in`](Each-in-Statement) loops
```
repeat 10 {
    print(idx)
}

each String in names {
    printf("names[%zu] = %S\n", idx, it)
}
```

### Type
[`idx`](idx) is always of type [`usize`](usize)