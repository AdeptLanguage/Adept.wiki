# unix/sys/select
[`unix/sys/select.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/unix/sys/select.adept) contains definitions from `<sys/select.h>`.

### Functions
- `foreign select(int, *fd_set, *fd_set, *fd_set, *timeval) int`

### Imported Files
```
import 'unix/fd_set.adept'
import 'unix/timeval.adept'
```
