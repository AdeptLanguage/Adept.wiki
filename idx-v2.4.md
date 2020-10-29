# Idx
[`idx`](idx-v2.4) is a variable created by the compiler, which is a mutable reference to the current iteration index within `repeat` and `each-in` loops
```
repeat 10 {
    print(idx)
}

each String in names {
    printf("names[%zu] = %S\n", idx, it)
}
```

### Type
[`idx`](idx-v2.4) is always of type [`usize`](usize-v2.4)