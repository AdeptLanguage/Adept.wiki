# array_util
[`2.5/array_util.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.5/array_util.adept) defines several utilities for dealing with [`Array`](Array-v2.5) values and [fixed array](Fixed-Array-Type-v2.5) values.

It mainly defines several `toString` functions for converting arrays to [`String`](String-v2.5)s.

#### Functions
- `func toString(array <$T> Array, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false, surrounding String = "") String`
  
  Converts an [`Array`](Array-v2.5) to a [`String`](String-v2.5).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.5/array_util.adept#L6-L18)

- `func toString(array <String> Array, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false) String`
  
  Override to convert a [`<String> Array`](Array-v2.5) to a [`String`](String-v2.5).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.5/array_util.adept#L20-L22)

- `func toString(array <*ubyte> Array, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false) String`
  
  Override to convert a [`<*ubyte> Array`](Array-v2.5) to a [`String`](String-v2.5).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.5/array_util.adept#L24-L26)

- `func toString(pointer *$T, length usize) String`
  
  Converts a primitive array to a [`String`](String-v2.5).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.5/array_util.adept#L40-L42)

- `func toString(fixed_array $#N $T) String`

  Converts a fixed array to a [`String`](String-v2.5).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.5/array_util.adept#L44-L46)

#### Methods
- `func toString(this *<$T> Array, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false, surrounding String = "") String`
  
  (Method) Converts an [`Array`](Array-v2.5) to a [`String`](String-v2.5).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.5/array_util.adept#L28-L30)

- `func toString(this *<String> Array, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false) String`
  
  (Method) Override to convert a [`<String> Array`](Array-v2.5) to a [`String`](String-v2.5).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.5/array_util.adept#L32-L34)

- `func toString(this *<*ubyte> Array, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false) String`
  
  (Method) Override to convert a [`<*ubyte> Array`](Array-v2.5) to a [`String`](String-v2.5).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.5/array_util.adept#L36-L38)

- `func asList(this *<$T> Array) <$T> List`

  Converts an [`Array`](Array-v2.5) to a [`List`](Array-v2.5) that references the data of the array.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.5/array_util.adept#L48-L50)

- `func map(this *<$T> Array, function func($~T) $S) <$S> List`
  
  Applies `function` to every item in an array to form a list.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.5/array_util.adept#L52-L54)

- `func map(this *<$T> Array, function func(*$T) $S) <$S> List`
  
  Applies `function` to every item in an array to form a list.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.5/array_util.adept#L56-L58)
