# Vector2f
`Vector2f` represents the type of a two float vector.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `Vector2f` | 8 bytes | None | `2.4/Vector2f.adept` |

#### Definition
```
struct Vector2f (x, y float)
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `x` | `float` | X Value |
| `y` | `float` | Y Value |

### Overloads
- `func __add__(a POD Vector2f, b POD Vector2f) Vector2f`
- `func __subtract__(a POD Vector2f, b POD Vector2f) Vector2f`
- `func __multiply__(a POD Vector2f, b POD Vector2f) Vector2f`
- `func __multiply__(a POD Vector2f, factor float) Vector2f`

### Functions
- `func vector2f(x, y float) Vector2f`

### Methods
- `func zero(this *Vector2f) void`
- `func set(this *Vector2f, x, y float) void`
- `func set(this *Vector2f, other Vector2f) void`
- `func add(this *Vector2f, other Vector2f) void`
- `func subtract(this *Vector2f, other Vector2f) void`
- `func multiply(this *Vector2f, other Vector2f) void`
- `func negate(this *Vector2f) void`
- `func negated(this *Vector2f) Vector2f`
- `func scale(this *Vector2f, amount float) void`
- `func normalize(this *Vector2f) void`
- `func cross(this *Vector2f, other Vector2f) float`
- `func length(this *Vector2f) float`
- `func dot(this *Vector2f, other Vector2f) float`
- `func lerp(this *Vector2f, other Vector2f, lerp float) void`
- `func lerp(this *Vector2f, other Vector2f) void`
- `func distance(this *Vector2f, other Vector2f) float`
- `func toString(this *Vector2f) String`
- `func print(this *Vector2f) void`
