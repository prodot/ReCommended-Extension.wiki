# Suggests to declare an implementation of the `IComparisonOperators<T, T, bool>` interface

## Applies to

* Non-nested classes that already implements the `IComparable<T>` interface.
* Non-nested structs that already implements the `IComparable<T>` interface.
* Non-nested records.

> [!TIP]
> A [context action](Declare-Implementation) is always available to declare an implementation of the `IComparisonOperators<T, T, bool>` interface.

> [!NOTE]
> The analyzer is only active when C# 11 or higher is used with the framework, which has the [`IComparisonOperators<TSelf,TOther,TResult>`](https://learn.microsoft.com/en-us/dotnet/api/system.numerics.icomparisonoperators-3) interface.

> [!NOTE]
> The analyzer can be configured or deactivated in the ReSharper Options or Rider Settings dialog.