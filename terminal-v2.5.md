# terminal
[`2.5/terminal.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept) defines several utilities for working with terminal input/output.

### Functions
- `func print(string String) void`

  Prints a [`String`](String-v2.5) to standard output.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L7-L10)

- `func print(string *ubyte) void`

  Prints a C-String to standard output.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L12-L14)

- `func print(thing $T) void`

  Prints a generic value to standard output.
  
  A `toString` function must exist for the type of `thing`. (e.g. `toString(MyType) String`)
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L16-L18)

- `func print(values ...) void`

  Prints a collection of values to standard output, each on their own line.
  
  Each value must be either a [`String`](String-v2.5) or primitive.
  
  Requires `__typeinfo__ && variadic_array_use_typeinfo` to be [`true`](transcendent-value-true-v2.5)
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L21-L23)

- `func place(string String) void`

  Prints a [`String`](String-v2.5) to standard output without a trailing newline.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L26-L28)

- `func place(string *ubyte) void`

  Prints a C-String to standard output without a trailing newline.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L30-L32)

- `func place(thing $T) void`

  Prints a generic value to standard output without a trailing newline.
  
  A `toString` function must exist for the type of `thing`. (e.g. `toString(MyType) String`)
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L34-L36)

- `func place(values ...) void`

  Prints a collection of values to standard output, each separated by a comma.
  
  Each value must be either a [`String`](String-v2.5) or primitive.
  
  Requires `__typeinfo__ && variadic_array_use_typeinfo` to be [`true`](transcendent-value-true-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L95-L97)

- `func placePlain(values ...) void`

  Prints a collection of values to standard output, without a trailing newline or separating character.
  
  Each value must be either a [`String`](String-v2.5) or primitive.
  
  Requires `__typeinfo__ && variadic_array_use_typeinfo` to be [`true`](transcendent-value-true-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L91-L93)

- `func newline() void`

  Prints a newline character to standard output.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L100-L102)

- `func scan() String`

  Reads a [`String`](String-v2.5) from standard input.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L104-L106)

- `func scan(prompt String) String`

  Prints a prompt to standard output and then reads a [`String`](String-v2.5) from standard input.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L108-L111)

- `func scan(result *$T) successful`

  Reads a `$T` from standard input.
  
  The function `func scan(prompt String, out result *$T) successful` must exist where `$T` is a specific type.

  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L113-L115)

- `func scan(prompt String, out result *String) successful`

  Prints a prompt to standard output and then reads a [`String`](String-v2.5) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L117-L120)

- `func scan(prompt String, out result **ubyte) successful`

  Prints a prompt to standard output and then reads a C-String from standard input.
  
  The resulting C-String will be heap-allocated and should be freed using either `free()` or `delete`.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L122-L125)

- `func scan(prompt String, out result *bool) successful`

  Prints a prompt to standard output and then reads a [`bool`](bool-v2.5) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L127-L130)

- `func scan(prompt String, out result *byte) successful`

  Prints a prompt to standard output and then reads a [`byte`](byte-v2.5) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L132-L136)

- `func scan(prompt String, out result *ubyte) successful`

  Prints a prompt to standard output and then reads a [`ubyte`](ubyte-v2.5) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L138-L142)

- `func scan(prompt String, out result *short) successful`

  Prints a prompt to standard output and then reads a [`short`](short-v2.5) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L144-L148)

- `func scan(prompt String, out result *ushort) successful`

  Prints a prompt to standard output and then reads a [`ushort`](ushort-v2.5) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L150-L154)

- `func scan(prompt String, out result *int) successful`

  Prints a prompt to standard output and then reads an [`int`](int-v2.5) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L156-L160)

- `func scan(prompt String, out result *uint) successful`

  Prints a prompt to standard output and then reads a [`uint`](uint-v2.5) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L162-L166)

- `func scan(prompt String, out result *long) successful`

  Prints a prompt to standard output and then reads a [`long`](long-v2.5) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L168-L172)

- `func scan(prompt String, out result *ulong) successful`

  Prints a prompt to standard output and then reads a [`ulong`](ulong-v2.5) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L174-L178)

- `func scan(prompt String, out result *float) successful`

  Prints a prompt to standard output and then reads a [`float`](float-v2.5) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L180-L184)

- `func scan(prompt String, out result *double) successful`

  Prints a prompt to standard output and then reads a [`double`](double-v2.5) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L186-L190)

### Less Relevant Functions
- `func skim() String`

  Reads a [`String`](String-v2.5) from standard input until the next non-leading space or newline.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L202-L227)

- `func skim(prompt String) String`

  Prints a prompt to standard output and then reads a [`String`](String-v2.5) from standard input until the next non-leading space or newline.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L229-L232)

- `func skimInt() int`

  Reads an [`int`](int-v2.5) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L234-L238)

- `func skimInt(prompt String) int`

  Prints a prompt to standard output and then reads an [`int`](int-v2.5) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L240-L244)

- `func skimIntInto(out result *int) successful`

  Reads an [`int`](int-v2.5) from standard input.
  
  Returns whether or not the input was successfully converted to an [`int`](int-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L246-L267)

- `func skimIntInto(prompt String, out result *int) successful`

  Prints a prompt to standard output and then reads an [`int`](int-v2.5) from standard input.
  
  Returns whether or not the input was successfully converted to an [`int`](int-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L269-L272)

- `func skimDouble() double`

  Reads an [`double`](double-v2.5) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L274-L277)

- `func skimDouble(prompt String) double`

  Prints a prompt to standard output and then reads a [`double`](double-v2.5) from standard input.
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L279-L283)

- `func skimDoubleInto(out result *double) successful`

  Reads an [`double`](double-v2.5) from standard input.
  
  Returns whether or not the input was successfully converted to a [`double`](double-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L285-L289)

- `func skimDoubleInto(prompt String, out result *double) successful`

  Prints a prompt to standard output and then reads a [`double`](double-v2.5) from standard input.
  
  Returns whether or not the input was successfully converted to an [`double`](double-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L291-L294)

- `func vplace(values VariadicArray, separator String = "", separator_after_last bool = true, ending String = "", fname *ubyte = 'vplace') void`
  
  Prints a collection of values in a [`VariadicArray`](VariadicArray-v2.5) to standard output.
  
  Requires `__typeinfo__ && variadic_array_use_typeinfo` to be [`true`](transcendent-value-true-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L39-L85)

- `func placeEx(separator String, separator_after_last bool, ending String, values ...)`

  Prints a collection of values in to standard output.
  
  Requires `__typeinfo__ && variadic_array_use_typeinfo` to be [`true`](transcendent-value-true-v2.5).
  
  [\[view src\]](https://github.com/AdeptLanguage/AdeptImport/blob/f4259ee3c7bbe2770086d0e296707d8a90844ce8/2.5/terminal.adept#L87-L89)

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
Other symbols are imported indirectly from [`2.5/cstdio.adept`](cstdio-v2.5)
