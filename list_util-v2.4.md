# list_util
[`2.4/list_util.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/f7fc6784ab7941e58d11d4974278becc254987c7/2.4/list_util.adept) contains utilities for working with [`List`](List-v2.4) values.

### Functions
- `func toString(list <$T> List, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false, surrounding String = "") String`
- `func toString(list <String> List, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false) String`
- `func toString(list <*ubyte> Array, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false) String`
- `func toString(pointer *$T, length usize) String`

### Methods
- `func toString(this *<String> List, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false) String`
- `func toString(this *<*ubyte> List, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false) String`
- `func asArray(this *<$T> List) <$T> Array`
