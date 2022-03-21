# >= Meta Expression
Gets whether one [transcendent value](Transcendent-Values) is greater or equal than another. Results in a value of either [`true`](transcendent-value-true) or [`false`](transcendent-value-false).
```
name >= "John"
```

This table shows what type is used to compare the two transcendent values
| (A >= B) compared as...   | A = Integer Value | A = Floating Point Value | A = String Value |
| ----------- | ----------- | ----------- | ----------- |
| B = Integer Value        | [Integer](transcendent-value-integer) | [Floating Point](transcendent-value-float) | [Integer](transcendent-value-integer) |
| B = Floating Point Value | [Floating Point](transcendent-value-float) | [Floating Point](transcendent-value-float) | [Floating Point](transcendent-value-float) |
| B = String Value         | [Integer](transcendent-value-integer)        | [Floating Point](transcendent-value-float) | [String](transcendent-value-string) |

See [meta expressions](Meta-Expressions) for more meta expressions