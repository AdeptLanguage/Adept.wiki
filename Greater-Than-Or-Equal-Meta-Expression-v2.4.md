# >= Meta Expression
Gets whether one [transcendent value](Transcendent-Values-v2.4) is greater or equal than another. Results in a value of either [`true`](transcendent-value-true-v2.4) or [`false`](transcendent-value-false-v2.4).
```
name >= "John"
```

This table shows what type is used to compare the two transcendent values
| (A >= B) compared as...   | A = Integer Value | A = Floating Point Value | A = String Value |
| ----------- | ----------- | ----------- | ----------- |
| B = Integer Value        | [Integer](transcendent-value-integer-v2.4) | [Floating Point](transcendent-value-float-v2.4) | [Integer](transcendent-value-integer-v2.4) |
| B = Floating Point Value | [Floating Point](transcendent-value-float-v2.4) | [Floating Point](transcendent-value-float-v2.4) | [Floating Point](transcendent-value-float-v2.4) |
| B = String Value         | [Integer](transcendent-value-integer-v2.4)        | [Floating Point](transcendent-value-float-v2.4) | [String](transcendent-value-string-v2.4) |

See [meta expressions](Meta-Expressions-v2.4) for more meta expressions