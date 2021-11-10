# unix/timeval
[`unix/timeval.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/unix/timeval.adept) defines the `timeval` type.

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
