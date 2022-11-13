# terminal
[`2.8/terminal.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/output.

### Functions
- `func print(string String) void`

  Prints a [`String`](String) to standard output.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L8-L15)

- `func print(string *ubyte) void`

  Prints a C-String to standard output.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L17-L19)

- `func print(thing $T) void`

  Prints a generic value to standard output.
  
  A `toString` function must exist for the type of `thing`. (e.g. `toString(MyType) String`)
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L21-L23)

- `func print(values ...) void`

  Prints a collection of values to standard output, each on their own line.
  
  Each value must be either a [`String`](String) or primitive.
  
  Requires `__typeinfo__ && variadic_array_use_typeinfo` to be [`true`](transcendent-value-true)
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L26-L28)

- `func place(string String) void`

  Prints a [`String`](String) to standard output without a trailing newline.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L31-L37)

- `func place(string *ubyte) void`

  Prints a C-String to standard output without a trailing newline.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L39-L41)

- `func place(thing $T) void`

  Prints a generic value to standard output without a trailing newline.
  
  A `toString` function must exist for the type of `thing`. (e.g. `toString(MyType) String`)
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L43-L45)

- `func place(values ...) void`

  Prints a collection of values to standard output, each separated by a comma.
  
  Each value must be either a [`String`](String) or primitive.
  
  Requires `__typeinfo__ && variadic_array_use_typeinfo` to be [`true`](transcendent-value-true).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L114-L116)

- `func placePlain(values ...) void`

  Prints a collection of values to standard output, without a trailing newline or separating character.
  
  Each value must be either a [`String`](String) or primitive.
  
  Requires `__typeinfo__ && variadic_array_use_typeinfo` to be [`true`](transcendent-value-true).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L110-L112)

- `func newline() void`

  Prints a newline character to standard output.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L119-L121)

- `func scan() String`

  Reads a [`String`](String) from standard input.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L123-L125)

- `func scan(prompt String) String`

  Prints a prompt to standard output and then reads a [`String`](String) from standard input.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L127-L134)

- `func scan(result *$T) successful`

  Reads a `$T` from standard input.
  
  The function `func scan(prompt String, out result *$T) successful` must exist where `$T` is a specific type.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L136-L138)

- `func scan(prompt String, out result *String) successful`

  Prints a prompt to standard output and then reads a [`String`](String) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L140-L143)

- `func scan(prompt String, out result **ubyte) successful`

  Prints a prompt to standard output and then reads a C-String from standard input.
  
  The resulting C-String will be heap-allocated and should be freed using either `free()` or `delete`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L145-L148)

- `func scan(prompt String, out result *bool) successful`

  Prints a prompt to standard output and then reads a [`bool`](bool) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L150-L153)

- `func scan(prompt String, out result *byte) successful`

  Prints a prompt to standard output and then reads a [`byte`](byte) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L155-L159)

- `func scan(prompt String, out result *ubyte) successful`

  Prints a prompt to standard output and then reads a [`ubyte`](ubyte) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L161-L165)

- `func scan(prompt String, out result *short) successful`

  Prints a prompt to standard output and then reads a [`short`](short) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L167-L171)

- `func scan(prompt String, out result *ushort) successful`

  Prints a prompt to standard output and then reads a [`ushort`](ushort) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L173-L177)

- `func scan(prompt String, out result *int) successful`

  Prints a prompt to standard output and then reads an [`int`](int) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L179-L183)

- `func scan(prompt String, out result *uint) successful`

  Prints a prompt to standard output and then reads a [`uint`](uint) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L185-L189)

- `func scan(prompt String, out result *long) successful`

  Prints a prompt to standard output and then reads a [`long`](long) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L191-L195)

- `func scan(prompt String, out result *ulong) successful`

  Prints a prompt to standard output and then reads a [`ulong`](ulong) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L197-L201)

- `func scan(prompt String, out result *float) successful`

  Prints a prompt to standard output and then reads a [`float`](float) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L203-L207)

- `func scan(prompt String, out result *double) successful`

  Prints a prompt to standard output and then reads a [`double`](double) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L209-L213)

### Less Relevant Functions
- `func skim() String`

  Reads a [`String`](String) from standard input until the next non-leading space or newline.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L251-L276)

- `func skim(prompt String) String`

  Prints a prompt to standard output and then reads a [`String`](String) from standard input until the next non-leading space or newline.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L278-L285)

- `func skimInt() int`

  Reads an [`int`](int) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L287-L291)

- `func skimInt(prompt String) int`

  Prints a prompt to standard output and then reads an [`int`](int) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L293-L301)

- `func skimIntInto(out result *int) successful`

  Reads an [`int`](int) from standard input.
  
  Returns whether or not the input was successfully converted to an [`int`](int).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L303-L324)

- `func skimIntInto(prompt String, out result *int) successful`

  Prints a prompt to standard output and then reads an [`int`](int) from standard input.
  
  Returns whether or not the input was successfully converted to an [`int`](int).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L326-L333)

- `func skimDouble() double`

  Reads an [`double`](double) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L335-L338)

- `func skimDouble(prompt String) double`

  Prints a prompt to standard output and then reads a [`double`](double) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L340-L348)

- `func skimDoubleInto(out result *double) successful`

  Reads an [`double`](double) from standard input.
  
  Returns whether or not the input was successfully converted to a [`double`](double).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L350-L354)

- `func skimDoubleInto(prompt String, out result *double) successful`

  Prints a prompt to standard output and then reads a [`double`](double) from standard input.
  
  Returns whether or not the input was successfully converted to an [`double`](double).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L356-L363)

- `func vplace(values VariadicArray, separator String = "", separator_after_last bool = true, ending String = "", fname *ubyte = 'vplace') void`
  
  Prints a collection of values in a [`VariadicArray`](VariadicArray) to standard output.
  
  Requires `__typeinfo__ && variadic_array_use_typeinfo` to be [`true`](transcendent-value-true).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L48-L99)

- `func placeEx(separator String, separator_after_last bool, ending String, values ...)`

  Prints a collection of values in to standard output.
  
  Requires `__typeinfo__ && variadic_array_use_typeinfo` to be [`true`](transcendent-value-true).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/2eb8b9e05864f782fc7b75b5e62346c5643b8b72/2.7/terminal.adept#L101-L108)

### Other Useful Indirectly Imported Functions
- `func printf(format String, arguments ...) int`
- `func fprintf(file *FILE, format String, arguments ...) int`
- `func scanf(format String, ...) int`
- `func fscanf(file *FILE, format String, ...) int`
- `foreign printf(*ubyte, ...) int`
- `foreign fprintf(*FILE, *ubyte, ...) int`
- `foreign sprintf(out *ubyte, *ubyte, ...) int`
- `foreign snprintf(out *ubyte, usize, *ubyte, ...) int`
- `foreign scanf(*ubyte, out ...) int`
- `foreign fscanf(*FILE, *ubyte, out ...) int`
- `foreign sscanf(*ubyte, *ubyte, out ...) int`
- `foreign vprintf(*ubyte, inout va_list) int`
- `foreign vfprintf(*FILE, *ubyte, inout va_list) int`
- `foreign vsprintf(out *ubyte, *ubyte, inout va_list) int`
- `foreign vsnprintf(out *ubyte, usize, *ubyte, inout va_list) int`
- `foreign vscanf(*ubyte, inout va_list) int`
- `foreign vfscanf(*FILE, *ubyte, inout va_list) int`
- `foreign vsscanf(*ubyte, *ubyte, inout va_list) int`

### Other Symbols
Other symbols are imported indirectly from [`2.8/cstdio.adept`](cstdio)
