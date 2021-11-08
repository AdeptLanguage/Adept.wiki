# unix/sys/ioctl
[`unix/sys/ioctl.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/a17626da6f5398c4521167e71d290aed36ef0649/unix/sys/ioctl.adept) contains definitions from `<sys/ioctl.h>`.

### Constants
```
define FIOCLEX = 536897025
define FIONCLEX = 536897026
define FIONREAD = 1074030207
define FIONBIO = 2147772030
define FIOASYNC = 2147772029
define FIOSETOWN = 2147772028
define FIOGETOWN = 1074030203
define FIODTYPE = 1074030202
```

### Functions
- `foreign ioctl(int, ulong, ...) int` (MacOS)
- `foreign ioctl(int, ulong, ptr) int` (non-MacOS)

### Settings
```
#default unix_sys_ioctl_ignore_warning false
```
