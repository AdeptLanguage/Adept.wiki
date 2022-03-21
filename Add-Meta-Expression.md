# + Meta Expression
Adds or concatenates two [transcendent values](Transcendent-Values)
```
12345 + 3.14159
```

This table shows the resulting type for adding two transcendent values
| (A + B)     | A = Integer Value | A = Floating Point Value | A = String Value |
| ----------- | ----------- | ----------- | ----------- |
| B = Integer Value        | [Integer](transcendent-value-integer) | [Floating Point](transcendent-value-float) | [String](transcendent-value-string) |
| B = Floating Point Value | [Floating Point](transcendent-value-float) | [Floating Point](transcendent-value-float) | [String](transcendent-value-string) |
| B = String Value         | [Integer](transcendent-value-integer)        | [Floating Point](transcendent-value-float) | [String](transcendent-value-string) |

See [meta expressions](Meta-Expressions) for more meta expressions