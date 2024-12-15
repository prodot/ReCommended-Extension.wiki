Welcome to the ReCommended-Extension wiki!

# C# Analyzers

### Redundant assertions

- Analyzes assertion statements and highlights them if they can be removed. [show more...](Redundant-Assertions)

### Annotations

- Analyzes not allowed, missing, or redundant usages of the `[NotNull]` and `[CanBeNull]` annotations.
- Analyzes not allowed `[ItemNotNull]` annotations.
- Analyzes `[SuppressMessage]` annotations without justifications.
- Analyzes simultaneously used `[Pure]` and `[MustUseReturnValue]` annotations.

[show more...](Annotations)

### Exceptions

- Analyzes `throw` statements and highlights exceptions that should never be thrown. [show more...](Unthrowable-Exceptions)
- Analyzes `catch` clauses and highlights exceptions that should never be caught. [show more...](Uncatchable-Exceptions)
- Analyzes whether exceptions are thrown in unexpected locations. [show more...](Throw-Exceptions-In-Unexpected-Locations)
- Analyzes when the `Exception` is caught without declaring an exception variable. [show more...](Catch-Clause-Without-Variable)

### `await` expressions

- Analyzes whether adding `.ConfigureAwait(false)` is recommended. [show more...](Redundant-Captured-Context)

### `ValueTask`/`ValueTask<T>` usages

- Analyzes whether `ValueTask` or `ValueTask<T>` values consumed more than once. [show more...](Possible-Multiple-Consumption)
- Analyzes whether `.GetAwaiter().GetResult()` is invoked for a `ValueTask` or `ValueTask<T>` [show more...](Intentional-Blocking-On-ValueTask)

### `async void` methods

- Analyzes "async void" methods and local functions and highlights when used inappropriately.
- Analyzes "async" lambda expressions (and anonymous methods as well) that return `void`.

[show more...](Avoid-Async-Void)

### Collections

- Suggests using collection expressions.
- Suggests using `Array.Empty<T>()` to reuse the immutable instance.
- Suggests using `new T[n]` to improve code readability, where _n_ is the element count. [show more...](Array-With-Default-Values-Initialization)

[show more...](Collections)

### LINQ

- Suggests using indexers or list patterns.
- Suggests using properties.
- Warns when accesing items by index for distinct collections.

[show more...](LINQ)

### Strings

- Suggests passing a single character.
- Suggests replacing expressions with known results.
- Suggests using other methods.
- Suggests using indexers or list patterns.
- Suggests using properties.
- Suggests removing redundant arguments.
- Suggests removing redundant method invocations.

[show more...](Strings)

### String Builders

- Suggests passing a single character.
- Suggests using other methods.
- Suggests removing redundant arguments.
- Suggests removing redundant method invocations.

[show more...](StringBuilder)

### Initialization of `ArgumentException` (or descendant) objects

- Analyzes whether parameter names are passed where the `message` argument is expected. [show more...](Argument-Exception-Constructor-Argument)

### Locks

- Analyzes `lock` statements and warns when objects with weak identities are used. [show more...](Locks-On-Objects-With-Weak-Identities)
- Analyzes whether `yield return` statement is used inside `lock` blocks. [show more...](Yield-Return-Inside-Lock)

### `IEquatable<T>`

- Suggests declaring an implementation of `IEqualityOperators<T, T, bool>` when `IEquatable<T>` is implemented for the type.
- Warns when a struct overrides `Equals` without implementing the `IEquatable<T>`.
- Warns when a type implements the `IEquatable<T>` interface without overring `Equals`.

[show more...](IEquatable)

### `IComparable<T>`

- Suggests declaring an implementation of `IComparisonOperators<T, T, bool>` when `IComparable<T>` is implemented for the type. [show more...](IComparable)

### Redundant `Invoke` usages

- Analyzes whether `Invoke` can be omitted for delegate types. [show mode...](Delegate-Invoke)

### Redundant base type declarations

- Analyzes whether declaring the base type can be omitted. [show more...](Redundant-Base-Type-Declaration)

### Conditional methods and attributes

- Dims method invocations if the method has the `[Conditional]` annotation, e.g. `Debug.Assert(...)`.
- Dims attribute usages if the attribute class has the `[Conditional]` annotation, e.g. `[SuppressMessage]`.

[show more...](Conditional-Invocations)

### Constructors

- Suggests using more appropriate visibility for `internal` constructors in abstract classes. [show more...](Internal-Constructors-in-Abstract-Classes)
- Analyzes invocations of methods annotated with the `[NotifyPropertyChangedInvocator]` from class constructors. [show more...](Redundant-Invocation-Of-Property-Change-Notifiers-From-Constructor)

### Regions

- Analyzes if `#region` scopes are overused. [show more...](Region-Clutter)

# C# Context Actions

### Declare implementation of
- `IEqualityOperators<T, T, bool>`
- `IComparisonOperators<T, T, bool>`

[show more...](Declare-Implementation)

### Set language injection

- Puts a C# comment to indicate that the next string literal contains a piece of code written in one of the programming languages supported by ReSharper (e.g. JSON, XML, CSS, HTML, regular expression, etc.) [show more...](Set-Language-Injection)

### Add code contract

- Suggests adding code contracts for commonly used scenarios. [show more...](Add-Contract)

### Annotate with

- `[NonNegativeValue]`
- `[Pure]`
- `[MustUseReturnValue]`
- `[InstantHandle]`
- `[LinqTunnel]`

[show more...](Annotate-With)

### XML Doc Comments

- Embrace with `<c>`...`</c>`
- Embed into `<see cref="..."/>`
- Embed into `<typeparamref name="..."/>`
- Embed into `<paramref name="..."/>`
- Reflow XML doc comments

[show more...](XML-Doc-Comments)

### Replace async method return type

- `Task` to `ValueTask` (and vice versa)
- `Task<T>` to `ValueTask<T>` (and vice versa)

[show more...](Toggle-Return-Type-Of-Async-Methods)

### String context actions

- Replace `string.IsNullOrEmpty` patterns [show more...](Replace-IsNullOrEmpty)

### Remove inline assertion

- Suggests to remove the `AssertNotNull` expression. [show more...](Remove-Inline-Assertion)

# XAML Analyzers

### Binding expressions

- Checks binding expressions without explicitly set `Mode`. [show more...](XAML-Binding-Without-Mode)
