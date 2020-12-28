# list_util
[`2.4/list_util.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.4/list_util.adept) contains utilities for working with [`List`](List-v2.4) values.

### Functions
- `func toString(list <$T> List, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false, surrounding String = "") String`
  
  Converts a [`List`](List-v2.4) to a [`String`](String-v2.4).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.4/list_util.adept#L6-L8)

- `func toString(list <String> List, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false) String`

  Override to convert a [`<String> List`](List-v2.4) to a [`String`](String-v2.4).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.4/list_util.adept#L10-L12)

- `func toString(list <*ubyte> List, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false) String`

  Override to convert a [`<*ubyte> List`](List-v2.4) to a [`String`](String-v2.4).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.4/list_util.adept#L14-L16)

### Methods
- `func toString(this *<$T> List, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false, surrounding String = "") String`
  
  (Method) Converts a [`List`](List-v2.4) to a [`String`](String-v2.4).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.4/list_util.adept#L18-L20)

- `func toString(this *<String> List, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false) String`
  
  (Method) Override to convert a [`<String> List`](List-v2.4) to a [`String`](String-v2.4).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.4/list_util.adept#L22-L24)

- `func toString(this *<*ubyte> List, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false) String`
  
  (Method) Override to convert a [`<*ubyte> List`](List-v2.4) to a [`String`](String-v2.4).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.4/list_util.adept#L26-L28)

- `func asArray(this *<$T> List) <$T> Array`

  Converts a [`List`](List-v2.4) to an [`Array`](Array-v2.4) that references the data of the list.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.4/list_util.adept#L30-L32)
