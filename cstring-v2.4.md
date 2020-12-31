# cstring
[`2.4/cstring.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/cfcba7e36154fdd2c71f7edfeb3e903af3f68f1b/2.4/cstring.adept) is a superset of [`sys/cstring.adept`](sys-cstring-v2.4).

The functions defined are variants of functions from [`sys/cstring.adept`](sys-cstring-v2.4), but have been made to work with [`String`](String-v2.4) values instead of C-Strings.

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
Other symbols are imported indirectly from [`sys/cstring.adept`](sys-cstring-v2.4)