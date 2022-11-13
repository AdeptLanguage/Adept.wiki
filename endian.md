# machine/endian
[`machine/endian.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.8/endian.adept) contains endianness utilities.

### Functions
- `func swapEndiannessShort(x short) short`
- `func swapEndiannessUShort(x ushort) ushort`
- `func swapEndiannessInt(x int) int`
- `func swapEndiannessUInt(x uint) uint`
- `func swapEndiannessLong(x long) long`
- `func swapEndiannessULong(x ulong) ulong`

### Other Useful Definitions
The compiler defines some other useful definitions related to endianness.
- [`__little_endian__`](transcendent-__little_endian__)
- [`__big_endian__`](transcendent-__big_endian__)
- [`__endianness__`](transcendent-__endianness__)