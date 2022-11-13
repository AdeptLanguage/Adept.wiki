# unix/fd_set
[`unix/fd_set.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/unix/fd_set.adept) contains definitions related to `fd_set`.

### Structures
```
struct fd_set (fds_bits 32 uint)
```

### Functions
- `func FD_ISSET(n int, p *fd_set) bool`
- `func FD_SET(n int, p *fd_set) void`
- `func FD_CLR(n int, p *fd_set) void`
- `func FD_ZERO(p *fd_set) void`

### Constants
```
define FD_SETSIZE = 1024
```