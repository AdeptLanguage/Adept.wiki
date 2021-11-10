# Vector3f
`Vector3f` represents the type of a three float vector.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `Vector3f` | 12 bytes | None | [`2.5/Vector3f.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/Vector3f.adept) |

#### Definition
```
struct Vector3f (x, y, z float)
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `x` | [`float`](float-v2.5) | X Value |
| `y` | [`float`](float-v2.5) | Y Value |
| `z` | [`float`](float-v2.5) | Z Value |

### Overloads
- `func __add__(a POD Vector3f, b POD Vector3f) Vector3f`
- `func __subtract__(a POD Vector3f, b POD Vector3f) Vector3f`
- `func __multiply__(a POD Vector3f, b POD Vector3f) Vector3f`
- `func __multiply__(a POD Vector3f, factor float) Vector3f`

### Functions
- `func vector3f(x, y, z float) Vector3f`
  
  Constructs a `Vector3f`.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L143)

### Methods
- `func zero(this *Vector3f) void`
  
  Sets all components of a vector to zero.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L6)

- `func set(this *Vector3f, x, y, z float) void`

  Sets the components of a vector.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L12)

- `func set(this *Vector3f, other Vector3f) void`

  Sets the components of a vector to those of another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L18)

- `func add(this *Vector3f, other Vector3f) void`

  Adds the components of a vector to another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L24)

- `func subtract(this *Vector3f, other Vector3f) void`

  Subtracts the components of a vector from another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L30)

- `func multiply(this *Vector3f, other Vector3f) void`

  Multiplies the components of a vector by another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L36)

- `func negate(this *Vector3f) void`

  Negates the components of a vector.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L42)

- `func negated(this *Vector3f) Vector3f`

  Returns a negated copy of a vector.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L48)

- `func scale(this *Vector3f, amount float) void`

  Scales a vector by a scalar.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L52)

- `func normalize(this *Vector3f) void`

  Normalizes a vector.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L58)

- `func cross(this *Vector3f, other Vector3f) void`

  Sets a `Vector3f` to the cross-product of it with another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L71)

- `func crossed(this *Vector3f, other Vector3f) Vector3f`

  Returns a the cross-product of a `Vector3f` with another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L84)

- `func length(this *Vector3f) float`

  Calculates the length of a vector.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L94)

- `func dot(this *Vector3f, other Vector3f) float`

  Calculates the dot product of two vectors.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L101)

- `func direction(this *Vector3f, other Vector3f) void`

  Sets a vector to a unit vector equal to the difference of it and another.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L105)

- `func lerp(this *Vector3f, other Vector3f, lerp float) void`

  Linearly interpolates between two vectors by `lerp` [0.0, 1.0] amount.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L117)

- `func lerp(this *Vector3f, other Vector3f) void`
  
  Linearly interpolates halfway between two vectors.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L123)

- `func distance(this *Vector3f, other Vector3f) float`
  
  Calculates the distance between two points.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L127)

- `func toString(this *Vector3f) String`

  Converts a vector to a [`String`](String-v2.5).

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L134)

- `func print(this *Vector3f) void`

  Prints a vector to stdout.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Vector3f.adept#L134)
