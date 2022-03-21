# sys/csignal
[`sys/csignal.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/sys/csignal.adept) defines symbols from `<signal.h>`.

### Functions
- `foreign signal(int, func(int) void) *func(int) void`
- `foreign raise(int) int`

### Signals
```
define SIGHUP = /* ??? */
define SIGINT = /* ??? */
define SIGQUIT = /* ??? */
define SIGILL = /* ??? */
define SIGTRAP = /* ??? */
define SIGABRT = /* ??? */
define SIGEMT = /* ??? */
define SIGFPE = /* ??? */
define SIGKILL = /* ??? */
define SIGBUS = /* ??? */
define SIGSEGV = /* ??? */
define SIGSYS = /* ??? */
define SIGPIPE = /* ??? */
define SIGALRM = /* ??? */
define SIGTERM = /* ??? */
define SIGURG = /* ??? */
define SIGSTOP = /* ??? */
define SIGTSTP = /* ??? */
define SIGCONT = /* ??? */
define SIGCHLD = /* ??? */
define SIGTTIN = /* ??? */
define SIGTTOU = /* ??? */
define SIGIO = /* ??? */
define SIGXCPU = /* ??? */
define SIGXFSZ = /* ??? */
define SIGVTALRM = /* ??? */
define SIGPROF = /* ??? */
define SIGWINCH = /* ??? */
define SIGINFO = /* ??? */
define SIGUSR1 = /* ??? */
define SIGUSR2 = /* ??? */
define SIG_DFL = cast func(int) void /* ??? */
define SIG_IGN = cast func(int) void /* ??? */
define SIG_ERR = cast func(int) void /* ??? */
```
