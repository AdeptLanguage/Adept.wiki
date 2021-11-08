# random
[`2.5/random.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/4dccba968feb91157ecf697696adf1564b0bde0d/2.5/random.adept) contains utilities for generating random numbers.

### Constants
```
define RANDOM_MAX   = /* ??? */
define RANDOM_RANGE = /* ??? */
```

### Functions
- `func randomize() void`

  Initializes random number generation.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/4dccba968feb91157ecf697696adf1564b0bde0d/2.5/random.adept#L49-L51)

- `func random() uint`

  Returns a random [`uint`](uint-v2.5) in the range `[0, RANDOM_RANGE)`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/4dccba968feb91157ecf697696adf1564b0bde0d/2.5/random.adept#L17-L23)

- `func random(upper_exclusive uint) uint`

  Returns a random [`uint`](uint-v2.5) in the range `[0, upper_exclusive)`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/4dccba968feb91157ecf697696adf1564b0bde0d/2.5/random.adept#L25-L43)

- `func random(lower_inclusive, upper_exclusive uint) uint`

  Returns a random [`uint`](uint-v2.5) in the range `[lower_inclusive, upper_exclusive)`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/4dccba968feb91157ecf697696adf1564b0bde0d/2.5/random.adept#L45-L47)

- `func normalizedRandom() double`

  Returns a random [`double`](double-v2.5) in the range `[0.0, 1.0)`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/4dccba968feb91157ecf697696adf1564b0bde0d/2.5/random.adept#L74-L76)

- `func randomSetSeed(seed uint) void`

  Sets the seed used to generate random numbers.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/4dccba968feb91157ecf697696adf1564b0bde0d/2.5/random.adept#L58-L64)

- `func randomInt(upper_exclusive int) int`

  Returns a random [`int`](int-v2.5) in the range `[0, upper_exclusive)`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/4dccba968feb91157ecf697696adf1564b0bde0d/2.5/random.adept#L66)

- `func randomInt(lower_inclusive, upper_exclusive int) int`

  Returns a random [`int`](int-v2.5) in the range `[lower_inclusive, upper_exclusive)`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/4dccba968feb91157ecf697696adf1564b0bde0d/2.5/random.adept#L67)

### Settings
```
#default random_use_mt19937 true
```
