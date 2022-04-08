# unix/timeval
[`unix/timeval.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/59030266ecb8f3f161e595adb59b755645f90a69/unix/timeval.adept) defines the `timeval` type.

### Type Aliases
```
alias suseconds_t = int
```

### Structures
```
struct timeval (tv_sec time_t, tv_usec suseconds_t)
```

### Imports
```
import 'sys/ctime.adept'
```
