# string_util
[`2.8/string_util.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.8/string_util.adept) defines several utilities for dealing with [`String`](String) values.

### Functions
- `func split(this *String, delimiter String) <String> List`

  Splits a [`String`](String) into multiple [`String`](String)s.
  
  Each occurrence of `delimiter` will mark where two strings should be separated.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/string_util.adept#L4-L29)

- `func splitIntoViews(this *String, delimiter String) <StringView> List`

  Splits a [`String`](String) into multiple [`String`](String)s.
  
  Each occurrence of `delimiter` will mark where two strings should be separated.
  
  Returns a [`List`](List) of [`String`](String) views that reference the data of the original string.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/string_util.adept#L31-L56)

- `func levenshtein(s1, s2 String) usize`

  Calculates the levenshtein distance between two [`String`](String)s.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/string_util.adept#L58-L95)

- `func getUntil(this *String, delimiter ubyte) String`

  Returns a copy of a string ranging up to the first occurrence of `delimiter`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/string_util.adept#L97-L103)

- `func getUntil(this *String, delimiter String) String`

  Returns a copy of a string ranging up to the first occurrence of `delimiter`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/string_util.adept#L105-L112)

- `func getUntilAsView(this *String, delimiter ubyte) StringView`

  Returns a view of a string ranging up to the first occurrence of `delimiter`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/string_util.adept#L114-L119)

- `func getUntilAsView(this *String, delimiter String) StringView`

  Returns a view of a string ranging up to the first occurrence of `delimiter`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/string_util.adept#L121-L128)

- `func atUntil(this *String, delimiter ubyte) usize`

  Returns where the first occurrence of `delimiter` is within a string.
  
  If `delimiter` is not in the string, then `this.length` will be returned.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/string_util.adept#L130-L139)

- `func atUntil(this *String, delimiter String) usize`

  Returns where the first occurrence of `delimiter` is within a string.
  
  If `delimiter` is not in the string, then `this.length` will be returned.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/string_util.adept#L141-L158)

- `func removeUntil(this *String, delimiter String) void`

  Removes everything in a string up to the first occurrence of `delimiter`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/string_util.adept#L160-L167)

- `func removedUntil(this *String, delimiter String) String`

  Returns a copy of a string with everything removed up to the first occurrence of `delimiter`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/string_util.adept#L169-L176)
