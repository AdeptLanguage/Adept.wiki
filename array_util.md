# array_util
[`2.8/array_util.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.8/array_util.adept) defines several utilities for dealing with [`Array`](Array) values and [fixed array](Fixed-Array-Type) values.

It mainly defines several `toString` functions for converting arrays to [`String`](String)s.

#### Functions
- `func toString(array <$T> Array, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false, surrounding String = "") String`
  
  Converts an [`Array`](Array) to a [`String`](String).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/array_util.adept#L6-L21)

- `func toString(array <String> Array, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false) String`
  
  Override to convert a [`<String> Array`](Array) to a [`String`](String).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/array_util.adept#L23-L25)

- `func toString(array <*ubyte> Array, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false) String`
  
  Override to convert a [`<*ubyte> Array`](Array) to a [`String`](String).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/array_util.adept#L27-L29)

- `func toString(pointer *$T, length usize) String`
  
  Converts a primitive array to a [`String`](String).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/array_util.adept#L43-L45)

- `func toString(fixed_array $#N $T) String`

  Converts a fixed array to a [`String`](String).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/array_util.adept#L47-L49)

#### Methods
- `func toString(this *<$T> Array, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false, surrounding String = "") String`
  
  (Method) Converts an [`Array`](Array) to a [`String`](String).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/array_util.adept#L31-L33)

- `func toString(this *<String> Array, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false) String`
  
  (Method) Override to convert a [`<String> Array`](Array) to a [`String`](String).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/array_util.adept#L35-L37)

- `func toString(this *<*ubyte> Array, separator = ", ", beginning = "[", ending String = "]", separator_after_last bool = false) String`
  
  (Method) Override to convert a [`<*ubyte> Array`](Array) to a [`String`](String).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/array_util.adept#L39-L41)

- `func asList(this *<$T> Array) <$T> List`

  Converts an [`Array`](Array) to a [`List`](Array) that references the data of the array.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/array_util.adept#L51-L53)

- `func map(this *<$T> Array, function func($~T) $S) <$S> List`
  
  Applies `function` to every item in an array to form a list.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/array_util.adept#L55-L57)

- `func map(this *<$T> Array, function func(*$T) $S) <$S> List`
  
  Applies `function` to every item in an array to form a list.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/array_util.adept#L59-L61)
