# string_util
[`2.5/string_util.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/string_util.adept) defines several utilities for dealing with [`String`](String-v2.5) values.

### Functions
- `func split(this *String, delimiter String) <String> List`

  Splits a [`String`](String-v2.5) into multiple [`String`](String-v2.5)s.
  
  Each occurence of `delimiter` will mark where two strings should be separated.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/string_util.adept#L2-L22)

- `func splitIntoViews(this *String, delimiter String) <StringView> List`

  Splits a [`String`](String-v2.5) into multiple [`String`](String-v2.5)s.
  
  Each occurence of `delimiter` will mark where two strings should be separated.
  
  Returns a [`List`](List-v2.5) of [`String`](String-v2.5) views that reference the data of the original string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/string_util.adept#L24-L44)

- `func levenshtein(s1, s2 String) usize`

  Calculates the levenshtein distance between two [`String`](String-v2.5)s.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/string_util.adept#L46-L79)

- `func getUntil(this *String, delimiter ubyte) String`

  Returns a copy of a string ranging upto the first occurence of `delimiter`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/string_util.adept#L81-L83)

- `func getUntil(this *String, delimiter String) String`

  Returns a copy of a string ranging upto the first occurence of `delimiter`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/string_util.adept#L85-L87)

- `func getUntilAsView(this *String, delimiter ubyte) StringView`

  Returns a view of a string ranging upto the first occurence of `delimiter`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/string_util.adept#L89-L91)

- `func getUntilAsView(this *String, delimiter String) StringView`

  Returns a view of a string ranging upto the first occurence of `delimiter`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/string_util.adept#L93-L95)

- `func atUntil(this *String, delimiter ubyte) usize`

  Returns where the first occurence of `delimiter` is within a string.
  
  If `delimiter` is not in the string, then `this.length` will be returned.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/string_util.adept#L97-L102)

- `func atUntil(this *String, delimiter String) usize`

  Returns where the first occurence of `delimiter` is within a string.
  
  If `delimiter` is not in the string, then `this.length` will be returned.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/string_util.adept#L104-L112)

- `func removeUntil(this *String, delimiter String) void`

  Removes everything in a string upto the first occurence of `delimiter`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/string_util.adept#L114-L116)

- `func removedUntil(this *String, delimiter String) String`

  Returns a copy of a string with everything removed upto the first occurence of `delimiter`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/string_util.adept#L118-L120)
