# machine/endian
[`machine/endian.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/machine/endian.adept) contains endianness utilities.

### Functions
- `func swapEndiannessShort(x short) short`
- `func swapEndiannessUShort(x ushort) ushort`
- `func swapEndiannessInt(x int) int`
- `func swapEndiannessUInt(x uint) uint`
- `func swapEndiannessLong(x long) long`
- `func swapEndiannessULong(x ulong) ulong`

### Other Useful Definitions
The compiler defines some other useful definitions related to endianness.
- [`__little_endian__`](transcendent-__little_endian__-v2.4)
- [`__big_endian__`](transcendent-__big_endian__-v2.4)
- [`__endianness__`](transcendent-__endianness__-v2.4)