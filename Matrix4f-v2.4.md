# Matrix4f
`Matrix4f` represents the type of a 4x4 float matrix.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `Matrix4f` | 64 bytes | None | `2.4/Matrix4f.adept` |

#### Definition
```
struct Matrix4f (array 16 float)
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `x` | `float` | X Value |
| `y` | `float` | Y Value |
| `z` | `float` | Z Value |

### Methods
- `func zero(this *Matrix4f) void`
- `func identity(this *Matrix4f) void`
- `func identity(this *Matrix4f, scale float) void`
- `func transpose(this *Matrix4f) void`
- `func determinant(this *Matrix4f) float`
- `func inverse(this *Matrix4f) void`
- `func toRotationMatrix(this *Matrix4f) void`
- `func multiply(this *Matrix4f, other Matrix4f) void`
- `func translate(this *Matrix4f, x, y, z float) void`
- `func translate(this *Matrix4f, xyz Vector3f) void`
- `func translateFromIdentity(this *Matrix4f, x, y, z float) void`
- `func translateFromIdentity(this *Matrix4f, xyz Vector3f) void`
- `func scale(this *Matrix4f, x, y, z float) void`
- `func scale(this *Matrix4f, xyz Vector3f) void`
- `func scaleFromIdentity(this *Matrix4f, x, y, z float) void`
- `func scaleFromIdentity(this *Matrix4f, xyz Vector3f) void`
- `func rotate(this *Matrix4f, angle, x, y, z float) void`
- `func rotate(this *Matrix4f, angle float, axis Vector3f) void`
- `func rotateFromIdentity(this *Matrix4f, angle, x, y, z float) void`
- `func rotateFromIdentity(this *Matrix4f, angle float, axis Vector3f) void`
- `func frustum(this *Matrix4f, left, right, bottom, top, near, far float) void`
- `func perspective(this *Matrix4f, fovy, aspect, near, far float) void`
- `func ortho(this *Matrix4f, left, right, bottom, top, near, far float) void`
- `func lookAt(this *Matrix4f, eye Vector3f, center Vector3f, up Vector3f) void`
- `func toString(this *Matrix4f) String`
- `func print(this *Matrix4f) void`
