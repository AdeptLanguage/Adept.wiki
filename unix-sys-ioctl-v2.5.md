# unix/sys/ioctl
[`unix/sys/ioctl.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/unix/sys/ioctl.adept) contains definitions from `<sys/ioctl.h>`.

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
