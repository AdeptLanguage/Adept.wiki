# Matrix4f
`Matrix4f` represents the type of a 4x4 float matrix.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `Matrix4f` | 64 bytes | None | [`2.5/Matrix4f.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.5/Matrix4f.adept) |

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
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L7)

- `func identity(this *Matrix4f) void`

  Sets matrix to the identity matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L11)

- `func identity(this *Matrix4f, scale float) void`

  Sets matrix to a scaled identity matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L19)

- `func transpose(this *Matrix4f) void`

  Sets a matrix to its transpose.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L27)

- `func determinant(this *Matrix4f) float`

  Computes a matrix's determinant.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L37)

- `func inverse(this *Matrix4f) void`

  Sets a matrix to its inverse if possible.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L51)

- `func toRotationMatrix(this *Matrix4f) void`

  Converts a matrix to a rotation matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L94)

- `func multiply(this *Matrix4f, other Matrix4f) void`

  Multiplies a matrix by another matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L102)

- `func translate(this *Matrix4f, x, y, z float) void`

  Translates a matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L134)
  
- `func translate(this *Matrix4f, xyz Vector3f) void`

  Translates a matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L142)
  
- `func translateFromIdentity(this *Matrix4f, x, y, z float) void`

  Translates a matrix after setting it to the identity matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L153)
  
- `func translateFromIdentity(this *Matrix4f, xyz Vector3f) void`

  Translates a matrix after setting it to the identity matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L158)
  
- `func scale(this *Matrix4f, x, y, z float) void`

  Scales a matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L163)
  
- `func scale(this *Matrix4f, xyz Vector3f) void`

  Scales a matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L170)
  
- `func scaleFromIdentity(this *Matrix4f, x, y, z float) void`

  Scales a matrix after setting it to the identity matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L180)
  
- `func scaleFromIdentity(this *Matrix4f, xyz Vector3f) void`

  Scales a matrix after setting it to the identity matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L185)
  
- `func rotate(this *Matrix4f, angle, x, y, z float) void`

  Rotates a matrix by `angle` in radians.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L190)
  
- `func rotate(this *Matrix4f, angle float, axis Vector3f) void`

  Rotates a matrix by `angle` in radians.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L234)
  
- `func rotateFromIdentity(this *Matrix4f, angle, x, y, z float) void`

  Rotates a matrix by `angle` in radians after setting it to the identity matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L282)
  
- `func rotateFromIdentity(this *Matrix4f, angle float, axis Vector3f) void`

  Rotates a matrix by `angle` in radians after setting it to the identity matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L287)
  
- `func frustum(this *Matrix4f, left, right, bottom, top, near, far float) void`

  Sets a matrix to a perspective matrix from a frustum.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L292)
  
- `func perspective(this *Matrix4f, fovy, aspect, near, far float) void`

  Sets a matrix to a perspective matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L315)
  
- `func ortho(this *Matrix4f, left, right, bottom, top, near, far float) void`

  Sets a matrix to an orthographic matrix.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L321)
  
- `func lookAt(this *Matrix4f, eye Vector3f, center Vector3f, up Vector3f) void`

  Sets a matrix to a perspective matrix via lookAt.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L344)
  
- `func toString(this *Matrix4f) String`

  Converts a matrix to a [`String`](String-v2.5)
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L344)
  
- `func print(this *Matrix4f) void`

  Prints a matrix to stdout
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/8e9f757e8846e84d82eed516b387a7bd4eed96c6/2.4/Matrix4f.adept#L420)
  