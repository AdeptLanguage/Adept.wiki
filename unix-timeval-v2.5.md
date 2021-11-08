# unix/timeval
[`unix/timeval.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/2982f1ff7de04e4866c502a0b85d177c6c667d3e/unix/timeval.adept) defines the `timeval` type.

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
