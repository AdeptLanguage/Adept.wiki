# Transcendent Values
Transcendent values are values used by the [preprocessor](Preprocessor-v2.4) that only exist at compile-time

Every transcendent value is one of the following:
- `undef`
- `null`
- `true`
- `false`
- integer
- floating-point value
- string value
- transcendant variable

### Meta Expressions
Transcendent values can be combined and operated on using meta expressions
- `+`
- `-`
- `*`
- `/`
- `%`
- `**`
- `==`
- `!=`
- `>`
- `>=`
- `<`
- `<=`
- `!`
- `&&`, `and`
- `||`, `or`
- `^`

# Intrinsic Transcendent Variables
The compiler defines some special transcendent variables, which are computed each time they're used
- `__typeinfo__`
- `__no_typeinfo__`
- `__file__`
- `__line__`
- `__column__`
- `__randmax__`

None of the above transcendent variables can be set by the programmer
