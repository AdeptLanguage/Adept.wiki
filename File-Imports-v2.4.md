# File Imports
Files can be imported using the `import` keyword
```
import stdlib_component
```
```
import “local_file.adept”
```
```
import ‘local_file.adept’
```

### Import Search Path
By default, Adept will look for files inside the local directory and the global `import` folder

See [import search path](Import-Search-Path-v2.4) for more information

### Common Imports
Files can be imported by specifying the name of a file after the `import` keyword
```
// ---------------
// main.adept
// ---------------

import "greet.adept"

func main {
    greet("Isaac")
}
```
```
// ---------------
// greet.adept
// ---------------

import String
import terminal

func greet(name String) {
    print("Welcome " + name)
}
```

### Standard Library Component Imports
Components of the standard library can be imported without specifying a version by doing:
```
import captain
```
When looking for standard library component, Adept will only search in the stdlib folder, which by default is the current version `2.4`.

For example, the above would resolve to `2.4/captain.adept`

The stdlib folder can be changed either with `-std=` or `pragma default_stdlib`.
```
adept -std=2.4-custom
```
```
pragma default_stdlib ‘2.4-custom’
```
See command line arguments and/or `pragma default_stdlib` for more information.