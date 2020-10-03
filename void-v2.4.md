# void
`void` is pseudo-type that represents the absence of a type.

Must often, it's used as the return type of functions/methods that don't return a value.

```
func doThings() void {
    doTask1()
    doTask2()
    doTask3()
}
```

### Does void* exist?
`*void` is not a valid type in Adept. Instead, use `ptr`.
