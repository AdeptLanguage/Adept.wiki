# Polymorphic Prerequisites
In some cases, it's desirable for polymorphs to only match against certain categories of types. This is the purpose of polymorphic prerequisites. Polymorphs can be given a prerequisite by appending `~` and the name of a prerequisite to the polymorph:
```
$T~__primitive__
```

### Standard Prerequisites
There are a handful of special prerequisites that the compiler defines, each made to filter different categories of types.

```
$T~__primitive__
```
The `__primitive__` prerequisite can be used so that `$T` only matches against primitive types. The types that match are:
- [`bool`](bool-v2.4)
- [`byte`](byte-v2.4)
- [`double`](double-v2.4)
- [`float`](float-v2.4)
- [`int`](int-v2.4)
- [`long`](long-v2.4)
- [`ptr`](ptr-v2.4)
- [`short`](short-v2.4)
- [`successful`](successful-v2.4)
- [`ubyte`](ubyte-v2.4)
- [`uint`](uint-v2.4)
- [`ulong`](ulong-v2.4)
- [`ushort`](ushort-v2.4)
- [`usize`](usize-v2.4)
- [`void`](void-v2.4)

```
$T~__number__
```
The `__number__` prerequisite can be used so that `$T` only matches against number-like types. The types that match are:
- [`bool`](bool-v2.4)
- [`byte`](byte-v2.4)
- [`double`](double-v2.4)
- [`float`](float-v2.4)
- [`int`](int-v2.4)
- [`long`](long-v2.4)
- [`short`](short-v2.4)
- [`successful`](successful-v2.4)
- [`ubyte`](ubyte-v2.4)
- [`uint`](uint-v2.4)
- [`ulong`](ulong-v2.4)
- [`ushort`](ushort-v2.4)
- [`usize`](usize-v2.4)

```
$T~__signed__
```
The `__signed__` prerequisite can be used so that `$T` only matches against signed integer types. The types that match are:
- [`byte`](byte-v2.4)
- [`short`](short-v2.4)
- [`int`](int-v2.4)
- [`long`](long-v2.4)

```
$T~__unsigned__
```
The `__unsigned__` prerequisite can be used so that `$T` only matches against unsigned integer types. The types that match are:
- [`ubyte`](ubyte-v2.4)
- [`ushort`](ushort-v2.4)
- [`uint`](uint-v2.4)
- [`ulong`](ulong-v2.4)
- [`usize`](usize-v2.4)

```
$T~__struct__
```
The `__struct__` prerequisite is deprecated and subject to change. It can be used so that `$T` only matches against non-primitive types.

### Old Struct Prerequisites (deprecated)
Old struct prerequisites are defined like normal prerequisites, except using the name of a struct type.
```
$V~Vector2f
```
Struct prerequisites match against other struct types that contain all the fields named in the specified struct type. Whether or not the fields are of the same type is not checked.