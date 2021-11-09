# \_\_compiler_version\_\_
`__compiler_version__` is a compiler-defined [transcendent variable](transcendent-variable-v2.5).

It will be a [float value](transcendent-value-float-v2.5) with version number of the compiler


### Usage Example
```
#if __compiler_version__ >= 2.3
    #print "Passed compiler version check"
    #halt
#end

#error "Compiler version is less than 2.2"
```
```
Passed compiler version check
```
