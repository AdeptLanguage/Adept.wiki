# Transcendent Values
Transcendent values are values used by the [preprocessor](Preprocessor) that only exist at compile-time

Every transcendent value is one of the following:
- [`undef`](transcendent-value-undef)
- [`null`](transcendent-value-null)
- [`true`](transcendent-value-true)
- [`false`](transcendent-value-false)
- [integer value](transcendent-value-integer)
- [floating-point value](transcendent-value-float)
- [string value](transcendent-value-string)
- [transcendant variable](transcendent-variable)

### Meta Expressions
Transcendent values can be combined and operated on using meta expressions
```
3.14159265 * view_radius ** 2
```
See [meta expressions](Meta-Expressions) for more information

# Intrinsic Transcendent Variables
The compiler defines some special transcendent variables
- [`__compiler__`](transcendent-__compiler__)
- [`__compiler_version__`](transcendent-__compiler_version__)
- [`__compiler_version_name__`](transcendent-__compiler_version_name__)
- [`__compiler_major__`](transcendent-__compiler_major__)
- [`__compiler_minor__`](transcendent-__compiler_minor__)
- [`__compiler_release__`](transcendent-__compiler_release__)
- [`__compiler_qualifier__`](transcendent-__compiler_qualifier__)
- [`__windows__`](transcendent-__windows__)
- [`__macos__`](transcendent-__macos__)
- [`__unix__`](transcendent-__unix__)
- [`__linux__`](transcendent-__linux__)
- `__wasm__`
- `__bsd__`
- `__freebsd__`
- `__openbsd__`
- `__netbsd__`
- `__dragonfly__`
- `__illumos__`
- `__haiku__`
- `__cygwin__`
- `__msys__`
- [`__little_endian__`](transcendent-__little_endian__)
- [`__big_endian__`](transcendent-__big_endian__)
- [`__endianness__`](transcendent-__endianness__)
- [`__typeinfo__`](transcendent-__typeinfo__)
- [`__no_typeinfo__`](transcendent-__no_typeinfo__)
- [`__file__`](transcendent-__file__)
- [`__line__`](transcendent-__line__)
- [`__column__`](transcendent-__column__)
- [`__stdlib__`](transcendent-__stdlib__)
- [`__randmax__`](transcendent-__randmax__)

# Injecting Transcendent Values
The value of a transcendent variable can be injected into source code using the `#get` meta directive
```
is_on_macos bool = #get __macos__
use_fullscreen_window bool = #get fullscreen
```

See [meta directives](Meta-Directives) for more information
