# \_\_compiler_version\_\_
`__compiler_version__` is a compiler-defined [transcendent variable](transcendent-variable-v2.4).

It will be a [string value](transcendent-value-string-v2.4) with information about the compiler


### Usage Example
```
#if __compiler_version__ >= '2.3'
    #print __compiler_version__
    #halt
#end

#error "Compiler version is less than 2.2"
```
```
2.4
```