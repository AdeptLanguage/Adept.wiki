# cstdlib
[`2.5/cstdlib.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/cstdlib.adept) is a superset of [`sys/cstdlib.adept`](sys-cstdlib-v2.5).

The functions defined are variants of functions from [`sys/cstdlib.adept`](sys-cstdlib-v2.5), but have been made to work with [`String`](String-v2.5) values instead of C-Strings or have been made to work with additional numeric types.

### Additional Functions
- `func atof(string String) double`
- `func atoi(string String) int`
- `func atol(string String) long`
- `func atoll(string String) long`
- `func strtod(string String) double`
- `func strtof(string String) float`
- `func strtol(string String) long`
- `func strtoll(string String) long`
- `func strtoul(string String) ulong`
- `func strtoull(string String) ulong`
- `func abs(value $T~__number__) $T`
- `func getenv(name String) String`
- `func getenv(name String, out result *String) successful`
- `func system(command String) int`

### Other Symbols
Other symbols are imported indirectly from [`sys/cstdlib.adept`](sys-cstdlib-v2.5)