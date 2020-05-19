Welcome to the ReCommended-Extension wiki!

# C# Analyzers

### Redundant null-forgiving operators or assertions

- Analyzes the null-forgiving operators or assertion statements and highlights them if they can be removed. [show more...](Redundant-Assertions)

### Annotations

- Analyzes not allowed, missing, or redundant usages of the `[NotNull]` and `[CanBeNull]` annotations.
- Analyzes not allowed `[ItemNotNull]` annotations.
- Analyzes `[SuppressMessage]` annotations without justifications.
- Analyzes simultaneously used `[Pure]` and `[MustUseReturnValue]` annotations.

[show more...](Annotations)

### Exceptions

- Analyzes the `throw` statements and highlights exceptions that should never be thrown. [show more...](Unthrowable-Exceptions)
- Analyzes the `catch` clauses and highlights exceptions that should never be caught. [show more...](Uncatchable-Exceptions)
- Analyzes whether exceptions are thrown in unexpected locations. [show more...](Throw-Exceptions-In-Unexpected-Locations)
- Analyzes when `Exception` is caught without declaring the exception variable. [show more...](Catch-Clause-Without-Variable)

### `await` expressions

- Analyzes whether the `async`/`await` keywords are redundant. [show more...](Redundant-Async-Await)
- Analyzes whether adding `.ConfigureAwait(false)` is recommended. [show more...](Redundant-Captured-Context)

### `ValueTask`/`ValueTask<T>` usages

- Analyzes whether `ValueTask` or `ValueTask<T>` values consumed more than once. [show more...](Possible-Multiple-Consumption)
- Analyzes whether `.GetAwaiter().GetResult()` is invoked for a `ValueTask` or `ValueTask<T>` [show more...](Intentional-Blocking-On-ValueTask)

### `async void` methods

- Analyzes the "async void" methods and local functions and highlights when used inappropriately.
- Analyzes the "async" lambda expressions (and anonymous methods as well) that return `void`.

[show more...](Avoid-Async-Void)

### Array initializations

- Suggests using `Array.Empty<T>()` to reuse the immutable instance. [show more...](Empty-Array-Initialization)
- Suggests using `new T[n]` to improve the code readability, where _n_ is the element count. [show more...](Array-With-Default-Values-Initialization)

### Initialization of `ArgumentException` (or descendant) objects

- Analyzes whether parameter names are passed where the `message` argument is expected. [show more...](Argument-Exception-Constructor-Argument)

### Locks

- Analyzes the `lock` statements and warns when objects with weak identities are used. [show more...](Locks-On-Objects-With-Weak-Identities)
- Analyzes whether `yield return` statement is used inside the `lock` block. [show more...](Yield-Return-Inside-Lock)

### Redundant `Invoke` usages

- Analyzes whether `Invoke` can be omitted for delegate types. [show mode...](Delegate-Invoke)

### Conditional methods and attributes

- Dims the method invocations if the method has the `[Conditional]` annotation, e.g. `Debug.Assert(...)`.
- Dims the attribute usage if the attribute class has the `[Conditional]` annotation, e.g. `[SuppressMessage]`.

[show more...](Conditional-Invocations)

### Constructors

- Suggests using more appropriate visibility for `internal` constructors in abstract classes. [show more...](Internal-Constructors-in-Abstract-Classes)
- Analyzes the invocation of methods annotated with `[NotifyPropertyChangedInvocator]` from the class constructor. [show more...](Redundant-Invocation-Of-Property-Change-Notifiers-From-Constructor)

### Regions

- Analyzes if `#region` scopes are overused. [show more...](Region-Clutter)

# C# Context Actions

### Set language injection

- Puts the C# comment to indicate that the next string literal contains a piece of code written in one of the programming languages supported by ReSharper (e.g. JSON, XML, CSS, HTML, regular expression, etc.) [show more...](Set-Language-Injection)

### Add code contract

- Suggests adding code contracts for commonly used scenarios. [show more...](Add-Contract)

### Annotate with

- `[NonNegativeValue]`
- `[Pure]`
- `[MustUseReturnValue]`
- `[InstantHandle]`
- `[LinqTunnel]`

[show more...](Annotate-With)

### Configure the `await` expression

- Suggests adding `.ConfigureAwait(false)`. [show more...](Add-Configure-Await)

### Remove inline assertion

- Suggests to remove the `AssertNotNull` expression. [show more...](Remove-Inline-Assertion)

# XAML Analyzers

### Binding expressions

- Checks binding expressions without explicitly set `Mode`. [show more...](XAML-Binding-Without-Mode)
