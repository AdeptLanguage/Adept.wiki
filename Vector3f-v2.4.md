# Vector3f
`Vector3f` represents the type of a three float vector.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `Vector3f` | 12 bytes | None | `2.4/Vector3f.adept` |

#### Definition
```
struct Vector3f (x, y, z float)
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `x` | `float` | X Value |
| `y` | `float` | Y Value |
| `z` | `float` | Z Value |

### Overloads
- `func __add__(a POD Vector3f, b POD Vector3f) Vector3f`
- `func __subtract__(a POD Vector3f, b POD Vector3f) Vector3f`
- `func __multiply__(a POD Vector3f, b POD Vector3f) Vector3f`
- `func __multiply__(a POD Vector3f, factor float) Vector3f`

### Functions
- `func vector3f(x, y, z float) Vector3f`

### Methods
- `func zero(this *Vector3f) void`
- `func set(this *Vector3f, x, y, z float) void`
- `func set(this *Vector3f, other Vector3f) void`
- `func add(this *Vector3f, other Vector3f) void`
- `func subtract(this *Vector3f, other Vector3f) void`
- `func multiply(this *Vector3f, other Vector3f) void`
- `func negate(this *Vector3f) void`
- `func negated(this *Vector3f) Vector3f`
- `func scale(this *Vector3f, amount float) void`
- `func normalize(this *Vector3f) void`
- `func cross(this *Vector3f, other Vector3f) void`
- `func crossed(this *Vector3f, other Vector3f) Vector3f`
- `func length(this *Vector3f) float`
- `func dot(this *Vector3f, other Vector3f) float`
- `func direction(this *Vector3f, other Vector3f) void`
- `func lerp(this *Vector3f, other Vector3f, lerp float) void`
- `func lerp(this *Vector3f, other Vector3f) void`
- `func distance(this *Vector3f, other Vector3f) float`
- `func toString(this *Vector3f) String`
- `func print(this *Vector3f) void`
