# Suggests to declare an implementation of the `IEqualityOperators<T, T, bool>` interface

## Applies to

* Non-nested classes that already implements the `IEquatable<T>` interface.
* Non-nested structs that already implements the `IEquatable<T>` interface.
* Non-nested records.

> [!TIP]
> A [context action](Declare-Implementation) is always available to declare an implementation of the `IEqualityOperators<T, T, bool>` interface.

> [!NOTE]
> The analyzer is only active when C# 11 or higher is used with the framework, which has the [`IEqualityOperators<TSelf,TOther,TResult>`](https://learn.microsoft.com/en-us/dotnet/api/system.numerics.iequalityoperators-3) interface.

# Warns when a struct overrides `Equals` without implementing the `IEquatable<T>` interface

## Applies to

* Structs

## References

- [CA1066: Implement IEquatable when overriding Equals](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca1066)

# Warns when a type implements the `IEquatable<T>` interface without overring `Equals`

## Applies to

* Classes
* Structs

> [!NOTE]
> The analyzers can be configured or deactivated in the ReSharper Options or Rider Settings dialog.

## References

- [CA1067: Override Equals when implementing IEquatable](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca1067)