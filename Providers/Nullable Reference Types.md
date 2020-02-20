# Nullable Reference Types

## Automatic Injection
This extension enables "on-the-fly" injection of the ReSharper annotations to power up the static code analysis. The source code is not "sacrified", i.e. physically applying ReSharper annotations is not needed anymore because the required information is already available in form of _nullable reference types_. The automatic injection is active only when the [nullable annotation context](https://docs.microsoft.com/en-us/dotnet/csharp/nullable-references#nullable-contexts) is enabled.

The referenced libraries are injected as well if they were built with the enabled nullable annotation context.

Injected ReSharper annotation|C# annotation
:-|:-
`[NotNull]`|`T`
`[CanBeNull]`|`T?`
`[ItemNotNull]`|`IEnumerable<T>` (or any type, which implements it), `Task<T>`, `ValueTask<T>`, or `Lazy<T>`
`[ItemCanBeNull]`|`IEnumerable<T?>` (or any type, which implements it), `Task<T?>`, `ValueTask<T?>`, or `Lazy<T?>`

The following declarations are automatically injected:

* fields
* properties
* indexers
* events
* methods
* constructors
* operators
* local functions (parameters only)
* delegates

#### Current Limitations

At the time of writing this (ReSharper 2019.3.1) the following features are not supported:

* Return values of local functions are not injected.
* Sometimes the code analysis engine does not propagate the nullability state for the unconstrained generic type, so it _incorrectly_ claims that the expression could be null (applying the _null forgiving operator_ `!` is ignored by ReSharper):
``` csharp
class Generic<T>
{
    public T Value { get; } // can be null (when T is nullable)
}

...

void Method(Generic<string> g)
{
    Console.WriteLine(g.Value.Length); // ReSharper: Possible 'System.NullReferenceException' (on "g.Value")
}
```

* Generic types are not injected with the `[ItemNotNull]` or `[ItemCanBeNull]` when they are not `IEnumerable<T>` (or any type, which implements it), `Task<T>`, `ValueTask<T>`, or `Lazy<T>`.
* Too deeply nested generic types are not injected, e.g. `List<Task<T>>` is only injected with the `[NotNull]` (for the list) and the `[ItemNotNull]` (for the list items, which are tasks). There is no supported way to apply the ReSharper annotation to the `T`.

:exclamation: **Pay attention to all compiler warnings. The C# compiler is able to detect more edge cases that are not covered by ReSharper due to its limitations.**

## Attributes

The system attributes (like `[AllowNull]` or `[MaybeNull]`) also affect how ReSharper annotations are injected. However, ReSharper's `[NotNull]` and `[CanBeNull]` annotations do not have an ability to express the "direction" (either input or output). When they are applied they always affect _both_ directions. Because of this the annotations are only injected when only one direction is declared unambiguously.

### Preconditions: `[AllowNull]` and `[DisallowNull]`

The equivalent ReSharper annotations are `[CanBeNull]` or `[NotNull]`, but only when applied to

* _by value_ and `in` parameters 
* write-only properties

#### Current Limitations

The ReSharper annotations are not injected when `[AllowNull]` or `[DisallowNull]` is applied to

* read-only and read-write properties
* `ref` parameters
* `value` parameter in property setters as `[param: AllowNull]` or `[param: DisallowNull]`
* fields

### Post-conditions: `[MaybeNull]` and `[NotNull]`

The equivalent ReSharper annotations are `[CanBeNull]` or `[NotNull]`, but only when applied to

* `out` parameters	
* read-only (not auto) properties
* methods

#### Current Limitations

The ReSharper annotations are not injected when `[MaybeNull]` or `[NotNull]` is applied to

* write-only and read-write properties
* `ref` parameters
* fields

The injected `[CanBeNull]` ReSharper annotation might not work for the `[MaybeNull]` attribute when ReSharper 2019.3.2 or higher is installed. (s. https://youtrack.jetbrains.com/issue/RSRP-478193#focus=streamItem-27-3948854.0-0)

### Conditional post-conditions: `[MaybeNullWhen(...)]`, `[NotNullWhen(...)]`, and `[NotNullIfNotNull(...)]`

The ReSharper annotations are not injected.

### Flow: `[DoesNotReturn]` and `[DoesNotReturnIf(...)]`

The ReSharper annotations are not injected.