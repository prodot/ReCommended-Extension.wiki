Suggest to use `new T[n]` to improve the code readability, where _n_ is the element count.

## Applies to

* `new T[] { d, default, default(T) }` where _d_ is the default value for the `T` (`null`, `0`, `false`, `'\0'`, or `new T()` where `T` is known to be value type)
* `new[] { d, default, default(T) }` where _d_ is the default value for the `T`
* `new[] { null as T, default }` where `T` is a reference type
* `T[] variable = { d }` variable or type field declaration with initialization where _d_ is the default value for the `T` (or the default expression)
* `T[] Property { get; } = { d };` auto property declaration with initialization where _d_ is the default value for the `T` (or the default expression)
* `T[] Property { get; set; } = { d };` auto property declaration with initialization where _d_ is the default value for the `T` (or the default expression)

:bulb: The quick-fix is available to replace the initialization.

## Current Limitations
- Only single-dimension arrays are supported
- Jagged arrays are not supported

:bulb: The analyzer can be deactivated in the ReSharper Options dialog.
