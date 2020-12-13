# '\_\_initializer\_list\_\_' function
The `__initializer_list__` function can be defined to specify how initializer lists are created

```
func __initializer_list__(array *$T, length usize) $I {
    
}
```
where
- `$T` is the element type of the initializer list
- `$I` is the type that will be used for initializer lists, usually something like `<$T> MyInitializerList`

This is usually not defined by the user, instead [`2.4/InitializerList.adept`](InitializerList-v2.4) provides the common definition used by most programmers

### Arguments
- `array` - Pointer to stack allocated array items
- `length` - Total number of items

