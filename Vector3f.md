# Vector3f
`Vector3f` represents the type of a three float vector.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `Vector3f` | 12 bytes | None | [`2.7/Vector3f.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Vector3f.adept) |

#### Definition
```
struct Vector3f (x, y, z float)
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `x` | [`float`](float) | X Value |
| `y` | [`float`](float) | Y Value |
| `z` | [`float`](float) | Z Value |

### Overloads
- `func __add__(a POD Vector3f, b POD Vector3f) Vector3f`
- `func __subtract__(a POD Vector3f, b POD Vector3f) Vector3f`
- `func __multiply__(a POD Vector3f, b POD Vector3f) Vector3f`
- `func __multiply__(a POD Vector3f, factor float) Vector3f`

### Functions
- `func Vector3f(x, y, z float) Vector3f`
  
  Constructs a `Vector3f`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L143-L149)

- `func vector3f(x, y, z float) Vector3f`
  
  Constructs a `Vector3f`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L143-L149)

### Methods
- `func zero(this *Vector3f) void`
  
  Sets all components of a vector to zero.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L6-L10)

- `func set(this *Vector3f, x, y, z float) void`

  Sets the components of a vector.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L12-L16)

- `func set(this *Vector3f, other Vector3f) void`

  Sets the components of a vector to those of another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L18-L22)

- `func add(this *Vector3f, other Vector3f) void`

  Adds the components of a vector to another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L24-L28)

- `func subtract(this *Vector3f, other Vector3f) void`

  Subtracts the components of a vector from another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L30-L34)

- `func multiply(this *Vector3f, other Vector3f) void`

  Multiplies the components of a vector by another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L36-L40)

- `func negate(this *Vector3f) void`

  Negates the components of a vector.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L42-L46)

- `func negated(this *Vector3f) Vector3f`

  Returns a negated copy of a vector.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L48-L50)

- `func scale(this *Vector3f, amount float) void`

  Scales a vector by a scalar.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L52-L56)

- `func normalize(this *Vector3f) void`

  Normalizes a vector.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L58-L69)

- `func cross(this *Vector3f, other Vector3f) void`

  Sets a `Vector3f` to the cross-product of it with another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L71-L82)

- `func crossed(this *Vector3f, other Vector3f) Vector3f`

  Returns a the cross-product of a `Vector3f` with another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L84-L92)

- `func length(this *Vector3f) float`

  Calculates the length of a vector.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L94-L99)

- `func dot(this *Vector3f, other Vector3f) float`

  Calculates the dot product of two vectors.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L101-L103)

- `func direction(this *Vector3f, other Vector3f) void`

  Sets a vector to a unit vector equal to the difference of it and another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L105-L115)

- `func lerp(this *Vector3f, other Vector3f, lerp float) void`

  Linearly interpolates between two vectors by `lerp` [0.0, 1.0] amount.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L117-L121)

- `func lerp(this *Vector3f, other Vector3f) void`
  
  Linearly interpolates halfway between two vectors.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L123-L125)

- `func distance(this *Vector3f, other Vector3f) float`
  
  Calculates the distance between two points.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L127-L132)

- `func toString(this *Vector3f) String`

  Converts a vector to a [`String`](String).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L134-L136)

- `func print(this *Vector3f) void`

  Prints a vector to stdout.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.4/Vector3f.adept#L138-L140)
