# Nullability Analysis
## Pessimistic Analysis Mode
> when entity doesn't have explicit [NotNull] attribute

Member   |No annotation   |Annotated with `[NotNull]`   |Annotated with `[CanBeNull]`   
---|---|---|---
Inherited members*||not allowed :bulb:|not allowed :bulb:
Iterator methods (not inherited*)|`[NotNull]` is missing||not allowed :bulb:
Async methods (not inherited*)||redundant :bulb:|not allowed :bulb:
Other members (not inherited*, reference-type declaration) and reference-type parameters|||redundant :bulb:

## Optimistic Analysis Mode
> when explicitly marked with [CanBeNull] attribute, or checked for 'null'

Member   |No annotation   |Annotated with `[NotNull]`   |Annotated with `[CanBeNull]`   
---|---|---|---
Inherited members*||not allowed :bulb:|not allowed :bulb:
Iterator methods (not inherited*)|`[NotNull]` is missing||not allowed :bulb:
Async methods (not inherited*)||redundant :bulb:|not allowed :bulb:
Other members (not inherited*, reference-type declaration) and reference-type parameters|`[NotNull]` or `[CanBeNull]` is missing||

\* overriding or implementing interface member

:bulb: The quick-fix is available to remove the annotation.

# Element (Value) Nullability Analysis

The `[ItemNotNull]` annotation is not allowed, if:
- the member overrides a virtual member or implements an interface member
- the type is not an `IEnumerable<T>` or its descendant, a `Task<T>`, or a `Lazy<T>`
- the element type `T` is not a reference type

:bulb: The quick-fix is available to remove the annotation.

# Missing Justification for Suppressions

Shows a warning when the `Justification` property is missing (or empty) in the `[SuppressMessage]` attribute.

The warning is not displayed for the unit test projects.

**Note**: currently only MS-Test projects are identified as unit test projects.

# Local Suppressions

Shows a warning when the ReSharper inspection is suppressed within a member body (as a code comment). A method- or type-level suppression should be used instead. This also enforces to write a justification.

# Simultaneously Used [Pure] and [MustUseReturnValue]

Highlights both annotations.

:bulb: The quick-fix is available to remove each annotation.

:bulb: The analyzer can be deactivated in the ReSharper Options dialog.
