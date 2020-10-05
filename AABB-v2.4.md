# AABB
`AABB` represents the type of an axis-aligned boundary box.

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `AABB` | ? bytes | Scoped | `2.4/AABB.adept` |

#### Definition
```
struct <$T> AABB (x, y, w, h $T)
```
where
```
$T is any comparable type
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `x` | `$T` | X Coordinate |
| `y` | `$T` | Y Coordinate |
| `w` | `$T` | Width |
| `h` | `$T` | Height |

### Memory Management
Children are freed when they run out of scope.

### Functions
- `func AABB(x, y, w, h $T) <$T> AABB`

### Methods
- `func intersecting(this *<$T> AABB, other POD <$T> AABB) bool`
- `func intersectingPoint(this *<$T> AABB, point_x, point_y POD $T) bool`