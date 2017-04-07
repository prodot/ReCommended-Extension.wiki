Welcome to the ReCommended-Extension wiki!

# Analyzers

## Redundant assertions

- Analyzes the assertion statements and highlights them if the assertion can be removed. [show more...](Redundant-Assertions)

## Annotations
- Analyzes not allowed, missing, or redundant usages of the `[NotNull]` and `[CanBeNull]` annotations.
- Analyzes not allowed `[ItemNotNull]` annotations.
- Analyzes `[SuppressMessage]` annotations without justifications.
- Analyzes simultaneously used `[Pure]` and `[MustUseReturnValue]` annotations.

[show more...](Annotations)

## Exceptions
- Analyzes the `throw` statements and highlights exceptions that should never be thrown. [show more...](Unthrowable-Exceptions)
- Analyzes the `catch` clauses and highlights exceptions that should never be caught. [show more...](Uncatchable-Exceptions)

## "async void" methods
- Analyzes the "async void" methods and local functions and highlights when used inappropriately.
- Analyzes the "async" lambda expressions (and anonymous methods as well) that return `void`.

[show more...](Avoid-Async-Void)

## Conditional methods and attributes

- Dims the method invocations if the method has the `[Conditional]` annotation, e.g. `Debug.Assert(...)`.
- Dims the attribute usage if the attribute class has the `[Conditional]` annotation, e.g. `[SuppressMessage]`.

[show more...](Conditional-Invocations)

## Redundant invocations
- Analyzes the invocation of methods annotated with `[NotifyPropertyChangedInvocator]` from the class constructor. [show more...](Redundant-Invocation-Of-Property-Change-Notifiers-From-Constructor)

# Context Actions

## Add code contract
- Suggests to add code contracts for commonly used scenarios. [show more...](Add-Contract)

## Annotate with

- `[ItemNotNull]`
- `[Pure]`
- `[MustUseReturnValue]`
- `[InstantHandle]`
- `[LinqTunnel]`

[show more...](Annotate-With)

## Configure the `await` expression
- Suggests to add `.ConfigureAwait(false)`. [show more...](Add-Configure-Await)

## Remove inline assertion
- Suggests to remove the `AssertNotNull` expression. [show more...](Remove-Inline-Assertion)
