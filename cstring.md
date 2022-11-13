# cstring
[`2.7/cstring.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/cstring.adept`](sys-cstring).

The functions defined are variants of functions from [`sys/cstring.adept`](sys-cstring), but have been made to work with [`String`](String) values instead of C-Strings.

### Additional Functions
- `func strcpy(out dest *String, src String) StringView`
- `func strncpy(out dest *String, src String, n usize) StringView`
- `func strcat(out dest *String, src String) StringView`
- `func strncat(out dest *String, src String, n usize) StringView`
- `func strcmp(str1 String, str2 String) int`
- `func strncmp(str1 String, str2 String, n usize) int`
- `func strchr(haystack String, character ubyte) StringView`
- `func strrchr(haystack String, character ubyte) StringView`
- `func strspn(string String, choices String) usize`
- `func strstr(str1 String, str2 String) long`
- `func strerrorConstant(errnum int) String`
- `func strlen(string String) usize`
- `func strdup(string String) String`

### Other Symbols
Other symbols are imported indirectly from [`sys/cstring.adept`](sys-cstring)