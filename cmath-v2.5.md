# cmath
[`2.5/cmath.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/c7c358fa8a55eba5abbc77158ce696f12c00906b/2.5/cmath.adept) is a superset of [`sys/cmath.adept`](sys-cmath-v2.5) with friendlier functions.

### Additional Constants
```
define HUGE_VAL  = 1.0e500
define HUGE_VALF = 1.0e50f
```

### Additional Functions
- `func acos(value float) float`
- `func asin(value float) float`
- `func atan(value float) float`
- `func atan2(a, b float) float`
- `func cos(value float) float`
- `func cosh(value float) float`
- `func sin(value float) float`
- `func sinh(value float) float`
- `func tan(value float) float`
- `func tanh(value float) float`
- `func exp(value float) float`
- `func log(value float) float`
- `func log10(value float) float`
- `func mod(in value double, out remainder *double) double`
- `func mod(in value float, out remainder *float) float`
- `func pow(a, b float) float`
- `func sqrt(value float) float`
- `func ceil(value float) float`
- `func abs(value double) double`
- `func abs(value float)  float`
- `func fabs(value float) float`
- `func floor(value float) float`
- `func fmod(a, b float) float`
- `func log(number $T~__number__) double`
- `func log10(number $T~__number__) double`
- `func exp(number $T~__number__) double`
- `func pow(a, b $T~__number__) double`
- `func sqrt(number $T~__number__) double`
- `func sin(number $T~__number__) double`
- `func cos(number $T~__number__) double`
- `func tan(number $T~__number__) double`
- `func sinh(number $T~__number__) double`
- `func cosh(number $T~__number__) double`
- `func tanh(number $T~__number__) double`
- `func atan(number $T~__number__) double`
- `func atan2(a, b $T~__number__) double`
- `func isinf(x float) bool`
- `func isinf(x double) bool`
- `func isfinite(x float) bool`
- `func isfinite(x double) bool`
- `func isnan(x float) bool`
- `func isnan(x double) bool`
- `func signbit(x float) bool`
- `func signbit(x double) bool`

### Other Symbols
Other symbols are imported indirectly from [`sys/cmath.adept`](sys-cmath-v2.5)
