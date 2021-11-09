# AABB
`AABB` represents the type of an axis-aligned boundary box.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `AABB` | ? bytes | Scoped | [`2.5/AABB.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/AABB.adept) |

#### Definition
```
struct <$T> AABB (x, y, w, h $T)
```
where
```
$T is any numeric type
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `x` | [`$T`](Polymorph-v2.5) | X Coordinate |
| `y` | [`$T`](Polymorph-v2.5) | Y Coordinate |
| `w` | [`$T`](Polymorph-v2.5) | Width |
| `h` | [`$T`](Polymorph-v2.5) | Height |

### Memory Management
Children are freed when they run out of scope.

### Functions
- `func AABB(x, y, w, h $T) <$T> AABB`

  Constructs an AABB.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/AABB.adept#L4-L8)

### Methods
- `func intersecting(this *<$T> AABB, other POD <$T> AABB) bool`

  Returns whether two AABBs are intersecting. Touching isn't considered intersecting.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/AABB.adept#L10-L12)

- `func intersectingPoint(this *<$T> AABB, point_x, point_y POD $T) bool`

  Returns whether an AABB intersects a point. Touching is considered intersecting.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/2.5/AABB.adept#L14-L16)
