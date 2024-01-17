# Suggests to declare an implementation of the `IComparisonOperators<T, T, bool>` interface

## Applies to

* Non-nested classes that already implements the `IComparable<T>` interface.
* Non-nested structs that already implements the `IComparable<T>` interface.
* Non-nested records.

:bulb: A [context action](Declare-Implementation) is always available to declare an implementation of the `IComparisonOperators<T, T, bool>` interface.

## Note

The analyzer is only active when C# 11 or higher is used with the framework, which has the [`IComparisonOperators<TSelf,TOther,TResult>`](https://learn.microsoft.com/en-us/dotnet/api/system.numerics.icomparisonoperators-3) interface.

:bulb: The analyzer can be deactivated in the ReSharper Options dialog.