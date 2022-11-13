# unix/timeval
[`unix/timeval.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/unix/timeval.adept) defines the `timeval` type.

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
