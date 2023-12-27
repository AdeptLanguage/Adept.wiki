# Data Types
### Primitive Data Types
- [void](void)
- [bool](bool)
- [byte](byte)
- [ubyte](ubyte)
- [short](short)
- [ushort](ushort)
- [int](int)
- [uint](uint)
- [long](long)
- [ulong](ulong)
- [usize](usize)
- [float](float)
- [double](double)
- [ptr](ptr)
- [successful](successful)

### Standard Library Types
- [String](String)
- [StringOwnership](StringOwnership)
- [List](List)
- [Array](Array)
- [Pair](Pair)
- [AsymmetricPair](Pair)
- [LinearMap](LinearMap)
- [Anything](Anything)
- [Optional](Optional)
- [Ownership](Ownership)
- [AABB](AABB)
- [Vector2f](Vector2f)
- [Vector3f](Vector3f)
- [Matrix4f](Matrix4f)
- [VariadicArray](VariadicArray)
- [InitializerList](InitializerList)
- [TypeInfo (experimental)](TypeInfo)

### Intrinsic Types for Runtime Type Information
- [Any](Any)
- [AnyType](AnyType)
- [AnyTypeKind](AnyTypeKind)
- [AnyPtrType](AnyPtrType)
- [AnyStructType](AnyStructType)
- [AnyUnionType](AnyUnionType)
- [AnyFuncPtrType](AnyFuncPtrType)
- [AnyFixedArrayType](AnyFixedArrayType)

### Other Intrinsic Types
- [va_list](va_list)

### Type Modifiers
- [`*` - `*Type` - Pointers](Pointer-Type)
- [`16` - `16 Type` - Fixed Arrays](Fixed-Array-Type)
- [`$#N` - `$#N Type` - Polycount Fixed Arrays](Polycount-Fixed-Array-Type)

### Type Elements
- [`$T` - Polymorph](Polymorph)
- [`$~T` - Loose Polymorph](Loose-Polymorph)
- [`$T~__primitive__` / `$T extends MyClass` - Polymorph with Prerequisite](Polymorphic-Prerequisites)
- [`func(ArgType1, ArgType2, ArgTypeN) ReturnType` - Function Pointer Type](Function-Pointer-Type)
