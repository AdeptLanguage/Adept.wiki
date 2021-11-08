# null (transcendent value)
`null` is a [transcendent value](Transcendent-Values-v2.5) that represents the absence of a value
```
#if target_platform == null
    #print_warning "Assuming UNIX-like platform"
#end
```

### Difference from undef
`null` should be used instead of [`undef`](transcendent-value-undef-v2.5) to represent the absence of a value
```
#set has_feature null
```

[`undef`](transcendent-value-undef-v2.5) is only meant as the value for [transcendent variables](transcendent-variable-v2.5) that haven't been assigned a value