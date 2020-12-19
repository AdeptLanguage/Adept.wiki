# Matrix4f
`Matrix4f` represents the type of a 4x4 float matrix.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `Matrix4f` | 64 bytes | None | [`2.4/Matrix4f.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept) |

#### Definition
```
struct Matrix4f (array 16 float)
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `array` | ` 16 float` | Values of elements, left to right, top to bottom |

### Methods
- `func zero(this *Matrix4f) void`
  
  Sets all elements of matrix to `0.0f`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L7-L9)

- `func identity(this *Matrix4f) void`

  Sets matrix to the identity matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L11-L17)

- `func identity(this *Matrix4f, scale float) void`

  Sets matrix to a scaled identity matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L19-L25)

- `func transpose(this *Matrix4f) void`

  Sets a matrix to its transpose.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L27-L35)

- `func determinant(this *Matrix4f) float`

  Computes a matrix's determinant.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L37-L49)

- `func inverse(this *Matrix4f) void`

  Sets a matrix to its inverse if possible.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L51-L92)

- `func toRotationMatrix(this *Matrix4f) void`

  Converts a matrix to a rotation matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L94-L100)

- `func multiply(this *Matrix4f, other Matrix4f) void`

  Multiplies a matrix by another matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L102-L132)

- `func translate(this *Matrix4f, x, y, z float) void`

  Translates a matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L134-L140)
  
- `func translate(this *Matrix4f, xyz Vector3f) void`

  Translates a matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L142-L151)
  
- `func translateFromIdentity(this *Matrix4f, x, y, z float) void`

  Translates a matrix after setting it to the identity matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L153-L156)
  
- `func translateFromIdentity(this *Matrix4f, xyz Vector3f) void`

  Translates a matrix after setting it to the identity matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L158-L161)
  
- `func scale(this *Matrix4f, x, y, z float) void`

  Scales a matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L163-L168)
  
- `func scale(this *Matrix4f, xyz Vector3f) void`

  Scales a matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L170-L178)
  
- `func scaleFromIdentity(this *Matrix4f, x, y, z float) void`

  Scales a matrix after setting it to the identity matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L180-L183)
  
- `func scaleFromIdentity(this *Matrix4f, xyz Vector3f) void`

  Scales a matrix after setting it to the identity matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L185-L188)
  
- `func rotate(this *Matrix4f, angle, x, y, z float) void`

  Rotates a matrix by `angle` in radians.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L190-L232)
  
- `func rotate(this *Matrix4f, angle float, axis Vector3f) void`

  Rotates a matrix by `angle` in radians.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L234-L280)
  
- `func rotateFromIdentity(this *Matrix4f, angle, x, y, z float) void`

  Rotates a matrix by `angle` in radians after setting it to the identity matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L282-L285)
  
- `func rotateFromIdentity(this *Matrix4f, angle float, axis Vector3f) void`

  Rotates a matrix by `angle` in radians after setting it to the identity matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L287-L290)
  
- `func frustum(this *Matrix4f, left, right, bottom, top, near, far float) void`

  Sets a matrix to a perspective matrix from a frustum.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L292-L313)
  
- `func perspective(this *Matrix4f, fovy, aspect, near, far float) void`

  Sets a matrix to a perspective matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L315-L319)
  
- `func ortho(this *Matrix4f, left, right, bottom, top, near, far float) void`

  Sets a matrix to an orthographic matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L321-L342)
  
- `func lookAt(this *Matrix4f, eye Vector3f, center Vector3f, up Vector3f) void`

  Sets a matrix to a perspective matrix via lookAt.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L344-L418)
  
- `func toString(this *Matrix4f) String`

  Converts a matrix to a [`String`](String-v2.4)
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L420-L427)
  
- `func print(this *Matrix4f) void`

  Prints a matrix to stdout
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/9caaa6ebf320298eca23740d6f71415970e26a83/2.4/Matrix4f.adept#L429-L435)
  