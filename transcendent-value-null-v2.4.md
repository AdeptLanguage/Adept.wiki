# null (transcendent value)
`null` is a [transcendent value](Transcendent-Values-v2.4) that represents the absence of a value
```
#if target_platform == null
    #print_warning "Assuming UNIX-like platform"
#end
```

### Difference from undef
`null` should be used instead of [`undef`](transcendent-value-undef-v2.4) to represent the absence of a value
```
#set has_feature null
```

[`undef`](transcendent-value-undef-v2.4) is only meant as the value for [transcendent variables](transcendent-value-variable-v2.4) that haven't been assigned a value