Context action   |When suggested   |Applies to   
---|---|---
Annotate with `[ItemNotNull]`|type is `IEnumerable<T>` (or descendant), or type is `Task<T>` (or any other generic task-like type), or `Lazy<T>` and `T` is a reference type|methods, parameters, properties, delegates, fields
Annotate with `[Pure]` (no observable state changes)|return type is not `void` or the method has `out` parameters and it does not have any `ref` parameter|methods (and replaces the `[MustUseReturnValue]` annotation, if exists)
Annotated with `[MustUseReturnValue]` (with observable state changes)|return type of the non-async method is not `void`|methods (and replaces the `[Pure]` annotation, if exists)
Annotate with `[InstantHandle]`|type is `IEnumerable<T>` (but not a descendant) or a delegate|parameters
Annotate with `[LinqTunnel]`|the method has at least one `IEnumerable<T>` (but not a descendant) parameter and the return type is also an `IEnumerable<T>` (but not a descendant)|methods
