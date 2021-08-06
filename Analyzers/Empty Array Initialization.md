Suggest using `Array.Empty<T>()` method to reuse the immutable instance.

## Applies to

- `new T[] { }` expressions
- `T[] variable = { }` variable or type field declaration with initialization
- `T[] Property { get; } = { };` auto property declaration with initialization
- `T[] Property { get; set; } = { };` auto property declaration with initialization

#### Does not apply to (supported by ReSharper)

- `new T[0]` expressions

:bulb: The quick-fix is available to replace the initialization.

## Note

The analyzer is only active if the used framework has the [`Array.Empty<T>()`](https://docs.microsoft.com/en-us/dotnet/api/system.array.empty) method.

:bulb: The analyzer can be deactivated in the ReSharper Options dialog.

## Rerences

- [CA1825: Avoid zero-length array allocations](https://docs.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca1825)