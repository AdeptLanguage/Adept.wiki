# cstdlib
[`2.4/cstdlib.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/c7c358fa8a55eba5abbc77158ce696f12c00906b/2.4/cstdlib.adept) is a superset of [`sys/cstdlib.adept`](sys-cstdlib-v2.4).

The functions defined are variants of functions from [`sys/cstdlib.adept`](sys-cstdlib-v2.4), but have been made to work with [`String`](String-v2.4) values instead of C-Strings or have been made to work with additional numeric types.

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
Other symbols are imported indirectly from [`sys/cstdlib.adept`](sys-cstdlib-v2.4)