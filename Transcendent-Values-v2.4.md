# Transcendent Values
Transcendent values are values that only exist at compile-time within meta expressions
- `undef` transcendant value
- `null` transcendant value
- `true` transcendant value
- `false` transcendant value
- integer transcendant value
- floating-point transcendant value
- string transcendant value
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
They cannot be set by the programmer
