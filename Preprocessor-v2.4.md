# Preprocessor
The preprocessor can be used to conditionally compile sections of code and perform basic computations

# Meta Directives
Meta directives can be used to invoke the preprocessor
```
#if use_secret_feature
    useSecret()
#end
```
See [meta directives](Meta-Directives-v2.4) for a full list of meta directives

# Transcendent Variables and Values
Transcendent variables/values are values that only exist at compile-time.

They can be used in combination with [meta directives](Meta-Directives-v2.4) to change which sections of code are compiled.
```
should_use_libcurl
```
See [transcendent values](Transcendent-Values-v2.4) for more information
