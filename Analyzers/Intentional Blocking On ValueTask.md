Warns that invoking `.GetAwaiter().GetResult()` for `ValueTask` or `ValueTask<T>` values might not block as intended.

## Applies to

- `.GetAwaiter().GetResult()` invoked for `ValueTask` and `ValueTask<T>` expressions.

> [!TIP]
> A quick fix is available to insert the `.AsTask()`, effectively replacing `.GetAwaiter().GetResult()` with `.AsTask().GetAwaiter().GetResult()`

> [!NOTE]
> The analyzer can be configured or deactivated in the ReSharper Options or Rider Settings dialog.

## References

- [Understanding the Whys, Whats, and Whens of ValueTask](https://devblogs.microsoft.com/dotnet/understanding-the-whys-whats-and-whens-of-valuetask/)