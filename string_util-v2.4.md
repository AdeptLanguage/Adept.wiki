# string_util
[`2.4/string_util.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.4/string_util.adept) defines several utilities for dealing with [`String`](String-v2.4) values.

### Functions
- `func split(this *String, delimiter String) <String> List`

  Splits a [`String`](String-v2.4) into multiple [`String`](String-v2.4)s.
  
  Each occurence of `delimiter` will mark where two strings should be separated.

  [\[view src\]]()

- `func splitIntoViews(this *String, delimiter String) <StringView> List`

  Splits a [`String`](String-v2.4) into multiple [`String`](String-v2.4)s.
  
  Each occurence of `delimiter` will mark where two strings should be separated.
  
  Returns a [`List`](List-v2.4) of [`String`](String-v2.4) views that reference the data of the original string.

  [\[view src\]]()

- `func levenshtein(s1, s2 String) usize`

  Calculates the levenshtein distance between two [`String`](String-v2.4)s.
  
  [\[view src\]]()

- `func getUntil(this *String, delimiter ubyte) String`

  Returns a copy of a string ranging upto the first occurence of `delimiter`.
  
  [\[view src\]]()

- `func getUntil(this *String, delimiter String) String`

  Returns a copy of a string ranging upto the first occurence of `delimiter`.
  
  [\[view src\]]()

- `func getUntilAsView(this *String, delimiter ubyte) StringView`

  Returns a view of a string ranging upto the first occurence of `delimiter`.
  
  [\[view src\]]()

- `func getUntilAsView(this *String, delimiter String) StringView`

  Returns a view of a string ranging upto the first occurence of `delimiter`.
  
  [\[view src\]]()

- `func atUntil(this *String, delimiter ubyte) usize`

  Returns where the first occurence of `delimiter` is within a string.
  
  If `delimiter` is not in the string, then `this.length` will be returned.
  
  [\[view src\]]()

- `func atUntil(this *String, delimiter String) usize`

  Returns where the first occurence of `delimiter` is within a string.
  
  If `delimiter` is not in the string, then `this.length` will be returned.
  
  [\[view src\]]()

- `func removeUntil(this *String, delimiter String) void`

  Removes everything in a string upto the first occurence of `delimiter`.
  
  [\[view src\]]()

- `func removedUntil(this *String, delimiter String) String`

  Returns a copy of a string with everything removed upto the first occurence of `delimiter`.
  
  [\[view src\]]()
