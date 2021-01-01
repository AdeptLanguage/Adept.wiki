# random
[`2.4/random.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/4dccba968feb91157ecf697696adf1564b0bde0d/2.4/random.adept) contains utilities for generating random numbers.

### Constants
```
define RANDOM_MAX   = /* ??? */
define RANDOM_RANGE = /* ??? */
```

### Functions
- `func randomize() void`
- `func random() uint`
- `func random(upper_exclusive uint) uint`
- `func random(lower_inclusive, upper_exclusive uint) uint`
- `func normalizedRandom() double`
- `func randomSetSeed(seed uint) void`
- `func randomInt(upper_exclusive int) int`
- `func randomInt(lower_inclusive, upper_exclusive int) int`

### Settings
```
#default random_use_mt19937 true
```
