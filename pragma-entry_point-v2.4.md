# pragma entry_point
`pragma entry_point` is a [pragma directive](Pragma-Directives-v2.4) that can be used to set the entry point of the program
```
pragma entry_point myEntryFunction
```

`pragma entry_point` must be used before any function declarations.

### Usage Example
```
pragma entry_point myEntryPoint

import "basics.adept"

func myEntryPoint {
    print("Hello World!")
}
```

See `--entry` in [command-line usage](Command-Line-Usage-v2.4) for compiler argument