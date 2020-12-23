# array_util
[`2.4/array_util.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/c7c358fa8a55eba5abbc77158ce696f12c00906b/2.4/array_util.adept) defines several utilities for dealing with [`Array`](Array-v2.4) values and [fixed array](Fixed-Array-Type-v2.4) values.

It mainly defines several `toString` functions for converting arrays to [`String`](String-v2.4)s.

#### Functions
- `func toString(array <$T> Array, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false, surrounding String = "") String`
  
  Converts an [`Array`](Array-v2.4) to a [`String`](String-v2.4).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/c7c358fa8a55eba5abbc77158ce696f12c00906b/2.4/array_util.adept#L6-L18)

- `func toString(array <String> Array, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false) String`
  
  Override to convert a [`<String> Array`](Array-v2.4) to a [`String`](String-v2.4).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/c7c358fa8a55eba5abbc77158ce696f12c00906b/2.4/array_util.adept#L20-L22)

- `func toString(array <*ubyte> Array, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false) String`
  
  Override to convert a [`<*ubyte> Array`](Array-v2.4) to a [`String`](String-v2.4).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/c7c358fa8a55eba5abbc77158ce696f12c00906b/2.4/array_util.adept#L24-L26)

- `func toString(pointer *$T, length usize) String`
  
  Converts a primitive array to a [`String`](String-v2.4).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/c7c358fa8a55eba5abbc77158ce696f12c00906b/2.4/array_util.adept#L40-L42)

- `func toString(fixed_array $#N $T) String`

  Converts a fixed array to a [`String`](String-v2.4).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/c7c358fa8a55eba5abbc77158ce696f12c00906b/2.4/array_util.adept#L44-L46)

#### Methods
- `func toString(this *<$T> Array, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false, surrounding String = "") String`
  
  (Method) Converts an [`Array`](Array-v2.4) to a [`String`](String-v2.4).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/c7c358fa8a55eba5abbc77158ce696f12c00906b/2.4/array_util.adept#L28-L30)

- `func toString(this *<String> Array, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false) String`
  
  (Method) Override to convert a [`<String> Array`](Array-v2.4) to a [`String`](String-v2.4).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/c7c358fa8a55eba5abbc77158ce696f12c00906b/2.4/array_util.adept#L32-L34)

- `func toString(this *<*ubyte> Array, separator String = ", ", beginning String = "[", ending String = "]", separator_after_last bool = false) String`
  
  (Method) Override to convert a [`<*ubyte> Array`](Array-v2.4) to a [`String`](String-v2.4).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/c7c358fa8a55eba5abbc77158ce696f12c00906b/2.4/array_util.adept#L36-L38)
