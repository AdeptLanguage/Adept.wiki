# machine/endian
[`machine/endian.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/a3b8b260862cd85c002556a2560f1305b3b81876/machine/endian.adept) contains endianness utilities.

### Functions
- `func swapEndiannessShort(x short) short`
- `func swapEndiannessUShort(x ushort) ushort`
- `func swapEndiannessInt(x int) int`
- `func swapEndiannessUInt(x uint) uint`
- `func swapEndiannessLong(x long) long`
- `func swapEndiannessULong(x ulong) ulong`

### Other Useful Definitions
The compiler defines some other useful definitions related to endianness.
- [`__little_endian__`](transcendent-__little_endian__-v2.5)
- [`__big_endian__`](transcendent-__big_endian__-v2.5)
- [`__endianness__`](transcendent-__endianness__-v2.5)