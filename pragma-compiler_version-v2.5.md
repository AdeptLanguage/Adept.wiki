# pragma compiler_version
`pragma compiler_version` is a [pragma directive](Pragma-Directives-v2.5) that's used to specify the target Adept version for the project

```
pragma compiler_version '2.5'
```

Versions are indicated by string literals.

### Difference from 'compiler_supports'
`compiler_version` should only be used by ​the ​main application code​​. For libraries, use [​`compiler_supports`](pragma-compiler_supports-v2.5)​ instead.