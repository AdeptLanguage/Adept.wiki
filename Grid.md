# Grid
`Grid` represents the type of an ownership managed 2D array.


### Specifications
| Type | Size | Possible Values | Memory Management Model | File |
|----|----|----|----|----|
| `Grid` | 24 bytes | Grids of a Single Type | Ownership | [`2.7/Grid.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Grid.adept) |

#### Definition
```
record <$T> Grid (data *$T, w, h int, ownership Ownership)

record GridCoord (x, y int)
```
where
```
$T is any valid type
```

#### Fields
| Name | Type | Description |
|----|----|----|
| `data` | [`*$T`](Polymorph) | Pointer to raw array of items |
| `w` | [`int`](int) | Width of grid |
| `h` | [`int`](int) | Height of grid |
| `ownership` | [`Ownership`](Ownership) | Whether this grid is responsible for freeing `data` |

#### Value Management Definitions
- `func __defer__(this *<$T> Grid)`
- `func __pass__(grid POD <$T> Grid) <$T> Grid`
- `func __array__(this *<$T> Grid) *$T`
- `func __length__(this *<$T> Grid) usize`
- `func __access__(this *<$T> Grid, index usize) *$T`
- `func __assign__(this *<$T> Grid, other POD <$T> Grid)`
- `func __equals__(a, b POD GridCoord) bool`

### Memory Management
Like [`Lists`](List), Grids are automatically freed when they run out of scope.

In order to pass grids around to other scopes, you can use the `commit()` method. `my_grid.commit()` gives up any ownership held by `my_grid` and returns a copy with the original's ownership.

### Functions
- `func Grid(w, h int, square $T) <$T> Grid`

  Constructs a `Grid` with a default element.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Grid.adept#L186-L190)

- `func GridCoord(index usize, w, _h int) GridCoord`

  Constructs a `GridCoord` by converting an index into the corresponding `x` and `y`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Grid.adept#L22-L34)

- `func commit(this *<$T> Grid) <$T> Grid`

  Changes the ownership of a `Grid` to be `Ownership::REFERENCE`. If the grid previously had ownership, then a grid value will be returned with `Ownership::GIVEN`, otherwise the original grid will be returned. This method is used for transferring ownership of internal array data of grids to other grids.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Grid.adept#L101-L112)

- `func donate(this *<$T> Grid) <$T> Grid`

  If the grid has ownership, then the grid's ownership will be changed to `Ownership::DONOR` and a grid value will be returned with `Ownership::GIVEN`, otherwise the original grid will be returned. This method is used for transferring ownership of internal array data of grids to other grids. If ownership was transferred, then the subject value will be completely invalidated and will be unable to be used afterwards.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Grid.adept#L114-L128)

- `func give(this *<$T> Grid) <$T> Grid`

  Like `commit(`), except requires ownership. Not having ownership will cause a runtime error.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Grid.adept#L130-L144)

- `func isValid(this *<$T> Grid, coord GridCoord) bool`

  Returns whether a given `GridCoord` is within the bounds of a `Grid`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Grid.adept#L146-L152)

- `func flipY(this *<$T> Grid) void`

  Flips a `Grid` upside-down.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/Grid.adept#L154-L170)

### Settings
```
#default Grid_bounds_checks        true
#default Grid_error_on_donor_usage true
```
