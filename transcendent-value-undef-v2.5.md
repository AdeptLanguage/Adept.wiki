# undef (transcendent value)
`undef` is the value of [transcendent variables](transcendent-variable-v2.5) that haven't been assigned a value
```
#print non_existent_transcendent_variable
```
```
undef
```

### Difference from 'null'
`undef` should NOT be assigned to transcendent variables by the programmer, instead [`null`](transcendent-value-null-v2.5) should be used
```
#set has_feature undef // BAD
```
```
#set has_feature null // GOOD
```
