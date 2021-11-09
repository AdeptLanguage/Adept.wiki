# \_\_compiler_qualifier\_\_
`__compiler_qualifier__` is a compiler-defined [transcendent variable](transcendent-variable-v2.5).

It will be a [string value](transcendent-value-string-v2.5) with a qualifier about the compiler

This value will usually be `""`. However with special builds, it may take on other values such as `"beta"`


### Usage Example
```
#print "Full version: " + __compiler_version_name__
#print "Compiler qualifier: " + __compiler_qualifier__
```
```
Full version: 2.5
Compiler qualifier: 
```
