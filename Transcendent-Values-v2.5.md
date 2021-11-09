# Transcendent Values
Transcendent values are values used by the [preprocessor](Preprocessor-v2.5) that only exist at compile-time

Every transcendent value is one of the following:
- [`undef`](transcendent-value-undef-v2.5)
- [`null`](transcendent-value-null-v2.5)
- [`true`](transcendent-value-true-v2.5)
- [`false`](transcendent-value-false-v2.5)
- [integer value](transcendent-value-integer-v2.5)
- [floating-point value](transcendent-value-float-v2.5)
- [string value](transcendent-value-string-v2.5)
- [transcendant variable](transcendent-variable-v2.5)

### Meta Expressions
Transcendent values can be combined and operated on using meta expressions
```
3.14159265 * view_radius ** 2
```
See [meta expressions](Meta-Expressions-v2.5) for more information

# Intrinsic Transcendent Variables
The compiler defines some special transcendent variables
- [`__compiler__`](transcendent-__compiler__-v2.5)
- [`__compiler_version__`](transcendent-__compiler_version__-v2.5)
- [`__compiler_version_name__`](transcendent-__compiler_version_name__-v2.5)
- [`__compiler_major__`](transcendent-__compiler_major__-v2.5)
- [`__compiler_minor__`](transcendent-__compiler_minor__-v2.5)
- [`__compiler_release__`](transcendent-__compiler_release__-v2.5)
- [`__compiler_qualifier__`](transcendent-__compiler_qualifier__-v2.5)
- [`__windows__`](transcendent-__windows__-v2.5)
- [`__macos__`](transcendent-__macos__-v2.5)
- [`__unix__`](transcendent-__unix__-v2.5)
- [`__linux__`](transcendent-__linux__-v2.5)
- [`__little_endian__`](transcendent-__little_endian__-v2.5)
- [`__big_endian__`](transcendent-__big_endian__-v2.5)
- [`__endianness__`](transcendent-__endianness__-v2.5)
- [`__typeinfo__`](transcendent-__typeinfo__-v2.5)
- [`__no_typeinfo__`](transcendent-__no_typeinfo__-v2.5)
- [`__file__`](transcendent-__file__-v2.5)
- [`__line__`](transcendent-__line__-v2.5)
- [`__column__`](transcendent-__column__-v2.5)
- [`__stdlib__`](transcendent-__stdlib__-v2.5)
- [`__randmax__`](transcendent-__randmax__-v2.5)

# Injecting Transcendent Values
The value of a transcendent variable can be injected into source code using the `#get` meta directive
```
is_on_macos bool = #get __macos__
use_fullscreen_window bool = #get fullscreen
```

See [meta directives](Meta-Directives-v2.5) for more information
