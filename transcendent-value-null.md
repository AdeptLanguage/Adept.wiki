# null (transcendent value)
`null` is a [transcendent value](Transcendent-Values) that represents the absence of a value
```
#if target_platform == null
    #print_warning "Assuming UNIX-like platform"
#end
```

### Difference from undef
`null` should be used instead of [`undef`](transcendent-value-undef) to represent the absence of a value
```
#set has_feature null
```

[`undef`](transcendent-value-undef) is only meant as the value for [transcendent variables](transcendent-variable) that haven't been assigned a value