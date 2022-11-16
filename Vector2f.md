# Vector2f
`Vector2f` represents the type of a two float vector.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `Vector2f` | 8 bytes | None | [`2.7/Vector2f.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Vector2f.adept) |

#### Definition
```
struct Vector2f (x, y float)
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `x` | [`float`](float) | X Value |
| `y` | [`float`](float) | Y Value |

### Overloads
- `func __add__(a POD Vector2f, b POD Vector2f) Vector2f`
- `func __subtract__(a POD Vector2f, b POD Vector2f) Vector2f`
- `func __multiply__(a POD Vector2f, b POD Vector2f) Vector2f`
- `func __multiply__(a POD Vector2f, factor float) Vector2f`

### Functions
- `func Vector2f(x, y float) Vector2f`
  
  Constructs a `Vector2f`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L100-L105)

- `func vector2f(x, y float) Vector2f`
  
  Constructs a `Vector2f`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L100-L105)

### Methods
- `func zero(this *Vector2f) void`
  
  Sets all components of a vector to zero.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L6-L9)

- `func set(this *Vector2f, x, y float) void`

  Sets the components of a vector.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L11-L14)

- `func set(this *Vector2f, other Vector2f) void`

  Sets the components of a vector to those of another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L16-L19)

- `func add(this *Vector2f, other Vector2f) void`

  Adds the components of a vector to another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L21-L24)

- `func subtract(this *Vector2f, other Vector2f) void`

  Subtracts the components of a vector from another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L26-L29)

- `func multiply(this *Vector2f, other Vector2f) void`

  Multiplies the components of a vector by another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L31-L34)

- `func negate(this *Vector2f) void`

  Negates the components of a vector.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L36-L39)

- `func negated(this *Vector2f) Vector2f`

  Returns a negated copy of a vector.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L41-L43)

- `func scale(this *Vector2f, amount float) void`

  Scales a vector by a scalar.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L45-L48)

- `func normalize(this *Vector2f) void`

  Normalizes a vector.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L50-L60)

- `func cross(this *Vector2f, other Vector2f) float`

  Calculates the cross-product of two vectors.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L62-L64)

- `func length(this *Vector2f) float`

  Calculates the length of a vector.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L66-L70)

- `func dot(this *Vector2f, other Vector2f) float`

  Calculates the dot product of two vectors.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L72-L74)

- `func lerp(this *Vector2f, other Vector2f, lerp float) void`

  Linearly interpolates between two vectors by `lerp` [0.0, 1.0] amount.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L76-L79)

- `func lerp(this *Vector2f, other Vector2f) void`

  Linearly interpolates halfway between two vectors.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L81-L83)

- `func distance(this *Vector2f, other Vector2f) float`

  Calculates the distance between two points.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L85-L89)

- `func toString(this *Vector2f) String`

  Converts a vector to a [`String`](String).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L91-L93)

- `func print(this *Vector2f) void`

  Prints a vector to stdout.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector2f.adept#L95-L97)
