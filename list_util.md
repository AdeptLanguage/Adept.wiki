# list_util
[`2.8/list_util.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.8/list_util.adept) contains utilities for working with [`List`](List) values.

### Functions
- `func toString(list <$T> List, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false, surrounding String = "") String`
  
  Converts a [`List`](List) to a [`String`](String).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/list_util.adept#L6-L8)

- `func toString(list <String> List, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false) String`

  Override to convert a [`<String> List`](List) to a [`String`](String).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/list_util.adept#L10-L12)

- `func toString(list <*ubyte> List, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false) String`

  Override to convert a [`<*ubyte> List`](List) to a [`String`](String).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/list_util.adept#L14-L16)

### Methods
- `func toString(this *<$T> List, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false, surrounding String = "") String`
  
  (Method) Converts a [`List`](List) to a [`String`](String).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/list_util.adept#L18-L20)

- `func toString(this *<String> List, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false) String`
  
  (Method) Override to convert a [`<String> List`](List) to a [`String`](String).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/list_util.adept#L22-L24)

- `func toString(this *<*ubyte> List, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false) String`
  
  (Method) Override to convert a [`<*ubyte> List`](List) to a [`String`](String).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/list_util.adept#L26-L28)

- `func asArray(this *<$T> List) <$T> Array`

  Converts a [`List`](List) to an [`Array`](Array) that references the data of the list.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/list_util.adept#L30-L32)
