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

# Transcendant Values
Transcendant values are values that only exist at compile-time
```
should_use_libcurl
```
See [transcendant values](Transcendant-Values-v2.4) for more information
