# pragma compiler_supports
`pragma compiler_supports` is a [pragma directive](Pragma-Directives-v2.5) that's used to ensure that a particular version of Adept is supported by the current compiler.

```
pragma compiler_supports '2.5'
```

Versions are indicated by string literals.

### Difference from 'pragma compiler_version'
`compiler_supports` should only be used by ​libraries​. Use [​`compiler_version`](pragma-compiler_version-v2.5)​ instead when targeting which version of Adept to use for the entire project.
