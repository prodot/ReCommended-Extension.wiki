# Nullability Analysis

## When Nullable Annotation Context is Enabled

Renders any usage of `[NotNull]`, `[CanBeNull]`, `[ItemNotNull]`, `[ItemCanBeNull]` as redundant and shows a suggestion to remove it.

## When Nullable Annotation Context is not Enabled
### Pessimistic Analysis Mode
> when entity doesn't have explicit [NotNull] attribute

Member|No annotation|Annotated with `[NotNull]`|Annotated with `[CanBeNull]`
:-|:-|:-|:-
Inherited members*||not allowed :bulb:|not allowed :bulb:
Iterator methods (not inherited*)|`[NotNull]` is missing||not allowed :bulb:
Async methods (not inherited*)||redundant :bulb:|not allowed :bulb:
Other members (not inherited*, reference-type declaration) and reference-type parameters|||redundant :bulb:

### Optimistic Analysis Mode
> when explicitly marked with [CanBeNull] attribute, or checked for 'null'

Member|No annotation|Annotated with `[NotNull]`|Annotated with `[CanBeNull]`   
:-|:-|:-|:-
Inherited members*||not allowed :bulb:|not allowed :bulb:
Iterator methods (not inherited*)|`[NotNull]` is missing||not allowed :bulb:
Async methods (not inherited*)||redundant :bulb:|not allowed :bulb:
Other members (not inherited*, reference-type declaration) and reference-type parameters|`[NotNull]` or `[CanBeNull]` is missing||

\* overriding or implementing interface member

:bulb: The quick-fix is available to remove the annotation.

### Element (Value) Nullability Analysis

The `[ItemNotNull]` annotation is not allowed, if:
- the member overrides a virtual member or implements an interface member
- the type is not an `IEnumerable<T>` (or any type, which implements it), a `Task<T>`, a `ValueTask<T>`, or a `Lazy<T>`
- the element type `T` is not a reference type

:bulb: The quick-fix is available to remove the annotation.

# Missing Justification for Suppressions

Shows a warning when the `Justification` property is missing (or empty) in the `[SuppressMessage]` or in the `[ExcludeFromCodeCoverage]` attribute.

The warning is not displayed for the unit test projects.

**Note**: currently only MS-Test, NUnit, and xUnit projects are identified as unit test projects.

# Local Suppressions

Shows a warning when the ReSharper inspection is suppressed within a member body (as a code comment). A method- or type-level suppression should be used instead. This also enforces to write a justification.

# Simultaneously Used [Pure] and [MustUseReturnValue]

Highlights both annotations.

:bulb: The quick-fix is available to remove each annotation.

# [NonNegativeValue]

- Shows a warning if the `[NonNegativeValue]` annotation is applied to a non-intergral numeric type.
- Highlights the `[NonNegativeValue]` annotation as redundant when it's applied to an unsigned numeric type or to a constant.

:bulb: The quick-fix is available to remove the annotation.

# [ValueRange(...)]

- Shows a warning if the `[ValueRange(...)]` annotation is applied to a non-intergral numeric type.
- Shows a warning when the `from` value is greater than the `to`  value.
- Shows a warning when the `[ValueRange(...)]` represents an interval, which is not compatible to the numeric type.
- Highlights the `[ValueRange(...)]` annotation as redundant when its range fully includes the type's range or it's applied to a constant.

:bulb: The quick-fix is available to remove the annotation.

- Shows a warning when the `from` or `to` value is out of the valid range for the numeric type.

:bulb: The quick-fix is available to fix the invalid boundary.

:bulb: The analyzer can be deactivated in the ReSharper Options dialog.
