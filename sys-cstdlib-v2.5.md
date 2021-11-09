# sys/cstdlib
[`sys/cstdlib.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/sys/cstdlib.adept) contains symbols from `<stdlib.h>`.

### Constants
```
define RAND_MAX = /* ??? */
```

### Functions
- `foreign system(*ubyte) int`
- `foreign exit(int) void`
- `foreign abort() void`
- `foreign atexit(func() void) void`
- `foreign calloc(usize, usize) ptr`
- `foreign free(ptr) void`
- `foreign malloc(usize) ptr`
- `foreign realloc(ptr, usize) ptr`
- `foreign atof(*ubyte) double`
- `foreign atoi(*ubyte) int`
- `foreign atol(*ubyte) long`
- `foreign strtod(*ubyte, out **ubyte) double`
- `foreign strtol(*ubyte, out **ubyte, int) long`
- `foreign strtoul(*ubyte, out **ubyte, int) ulong`
- `foreign abs(int) int`
- `foreign labs(long) long`
- `foreign getenv(*ubyte) *ubyte`
- `foreign qsort(out ptr, usize, usize, ptr) void`
- `foreign bsearch(ptr, ptr, usize, usize, func(ptr, ptr) int) ptr`
- `foreign rand() int`
- `foreign srand(uint) void`

### Settings
```
#default sys_cstdlib_rand_max 0
#default sys_cstdlib_show_rand_max_warning true
```