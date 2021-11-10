# cstdio
[`2.5/cstdio.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/cstdio.adept) is a superset of [`sys/cstdio.adept`](sys-cstdio-v2.5).

The functions defined are variants of functions from [`sys/cstdio.adept`](sys-cstdio-v2.5), but have been made to work with [`String`](String-v2.5) values instead of C-Strings.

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
Other symbols are imported indirectly from [`sys/cstdio.adept`](sys-cstdio-v2.5)