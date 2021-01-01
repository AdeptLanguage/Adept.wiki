# parse
[`2.4/parse.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/4dccba968feb91157ecf697696adf1564b0bde0d/2.4/parse.adept) contains utilities with converting [`String`](String-v2.4) values to/from other types.

### Methods
- `func toBool(this *String) bool`
- `func toBool(this *String, out result *bool) successful`
- `func toUbyte(this *String) ubyte`
- `func toUshort(this *String) ushort`
- `func toUint(this *String) uint`
- `func toUlong(this *String) ulong`
- `func toByte(this *String) byte`
- `func toShort(this *String) short`
- `func toInt(this *String) int`
- `func toLong(this *String) long`
- `func toFloat(this *String) float`
- `func toDouble(this *String) double`
- `func toUsize(this *String) usize`

### Functions
- `func sprintf(out result *String, format String, arguments ...) int`
- `func sprintf(format String, arguments ...) String`
- `func vsprintf(out result *String, format String, arguments VariadicArray) int`
- `func toBool(string String) bool`
- `func toByte(string String) byte`
- `func toUbyte(string String) ubyte`
- `func toShort(string String) short`
- `func toUshort(string String) ushort`
- `func toInt(string String) int`
- `func toUint(string String) uint`
- `func toLong(string String) long`
- `func toUlong(string String) ulong`
- `func toUsize(string String) usize`
- `func toFloat(string String) float`
- `func toDouble(string String) double`
- `func toString(value *ubyte) String`
- `func toString(value ptr) String`
- `func toString(value bool) String`
- `func toString(value byte) String`
- `func toString(value short) String`
- `func toString(value int) String`
- `func toString(value long) String`
- `func toString(value ubyte) String`
- `func toString(value ushort) String`
- `func toString(value uint) String`
- `func toString(value ulong) String`
- `func toString(value float) String`
- `func toString(value double) String `
- `func toHexString(value byte) String`
- `func toHexString(value short) String`
- `func toHexString(value int) String`
- `func toHexString(value long) String`
- `func toHexString(value long, min_digits usize) String`
- `func toHexString(value ptr) String`
- `func toHexString(value ubyte) String`
- `func toHexString(value ushort) String`
- `func toHexString(value uint) String`
- `func toHexString(value ulong) String`
- `func toHexString(value ulong, min_digits usize) String`

### Settings
```
#default vsprintf_type_checks __typeinfo__
```
