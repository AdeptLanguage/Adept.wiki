# cstdio
[`2.4/cstdio.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/c7c358fa8a55eba5abbc77158ce696f12c00906b/2.4/cstdio.adept) is a superset of [`sys/cstdio.adept`](sys-cstdio-v2.4).

The functions defined are variants of functions from [`sys/cstdio.adept`](sys-cstdio-v2.4), but have been made to work with [`String`](String-v2.4) values instead of C-Strings.

### Additional Functions
- `func printf(format String, arguments ...) int`
- `func fprintf(file *FILE, format String, arguments ...) int`
- `func remove(filename String) int`
- `func rename(old_name String, new_name String) int`
- `func fopen(filename String, mode String) *FILE`
- `func freopen(filename String, mode String, stream *FILE) *FILE`
- `func scanf(format String, ...) int`
- `func fscanf(file *FILE, format String, ...) int`
- `func sscanf(string String, format String, ...) int`
- `func fgets(max_line int, file *FILE) String`
- `func fgets(max_line int, file *FILE, out result *String) successful`
- `func fputs(string String, file *FILE) int`
- `func gets() String`

### Other Symbols
Other symbols are imported indirectly from [`sys/cstdio.adept`](sys-cstdio-v2.4)