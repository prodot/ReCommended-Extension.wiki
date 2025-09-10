Shows a warning when exceptions are thrown in unexpected locations.

| Unexpected Location                                       | Allowed exceptions (incl. all derivatives)                                                        |
|-----------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| property getters                                          | `InvalidOperationException`, `NotSupportedException`                                              |
| indexer getters                                           | `ArgumentException`, `InvalidOperationException`, `KeyNotFoundException`, `NotSupportedException` |
| event accessors                                           | `ArgumentException`, `InvalidOperationException`, `NotSupportedException`                         |
| static constructors                                       | _none_                                                                                            |
| finalizers                                                | _none_                                                                                            |
| equality operators (`==` and `!=`)                        | _none_                                                                                            |
| implicit cast operators                                   | _none_                                                                                            |
| `object.Equals` method overrides                          | _none_                                                                                            |
| `object.GetHashCode` method overrides                     | _none_                                                                                            |
| `object.ToString` method overrides                        | _none_                                                                                            |
| `IEquatable<T>.Equals` method implementations             | _none_                                                                                            |
| `IEqualityComparer.Equals` method implementations         | _none_                                                                                            |
| `IEqualityComparer.GetHashCode` method implementations    | `ArgumentException`                                                                               |
| `IEqualityComparer<T>.Equals` method implementations      | _none_                                                                                            |
| `IEqualityComparer<T>.GetHashCode` method implementations | `ArgumentException`                                                                               |
| `IDisposable.Dispose` method implementations              | _none_                                                                                            |
| `IAsyncDisposable.DisposeAsync` method implementations    | _none_                                                                                            |
| `Dispose(false)` code paths                               | _none_                                                                                            |
| finally blocks                                            | _none_                                                                                            |
| exception filter expressions                              | _none_                                                                                            |

> [!NOTE]
> No warning is shown when the `UnreachableException` is thrown.

> [!IMPORTANT]
> **Known Limitations**
>
> * Only _direct_ `throw` expressions and statements are evaluated. Exceptions thrown by called methods are not evaluated.
> * The `Dispose(false)` code path is checked regardless of whether it's called by the finalizer.

> [!NOTE]
> The analyzer can be configured or deactivated in the ReSharper Options or Rider Settings dialog.

## References

- [CA1065: Do not raise exceptions in unexpected locations](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca1065)
- [CA2219: Do not raise exceptions in exception clauses](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca2219)