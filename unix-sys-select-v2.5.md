# unix/sys/select
[`unix/sys/select.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/a17626da6f5398c4521167e71d290aed36ef0649/unix/sys/select.adept) contains definitions from `<sys/select.h>`.

### Functions
- `foreign select(int, *fd_set, *fd_set, *fd_set, *timeval) int`

### Imported Files
```
import 'unix/fd_set.adept'
import 'unix/timeval.adept'
```
