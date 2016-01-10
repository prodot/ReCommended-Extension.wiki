Welcome to the ReCommended-Extension wiki!

# Analyzers

## Redundant assertions

- Analyzes the assertion statements and highlights them if the assertion can be removed. [show more...](Analyzers\Redundant Assertions)

## Annotations
- Analyzes not allowed, missing, or redundant usages of the `[NotNull]` and `[CanBeNull]` annotations.
- Analyzes not allowed `[ItemNotNull]` annotations.
- Analyzes `[SuppressMessage]` annotations without justifications.
- Analyzes simultaneously used `[Pure]` and `[MustUseReturnValue]` annotations.

[show more...](Analyzers/Annotations.md)

## Exceptions
- Analyzes the `throw` statements and highlights exceptions that should never be thrown. [show more...](Analyzers\UnthrowableExceptions.md)
- Analyzes the `catch` clauses and highlights exceptions that should never be caught. [show more...](Analyzers\UncatchableExceptions.md)

## "async void" methods
- Analyzes the "async void" methods and highlights when used inappropriately.
- Analyzes the "async" lambda expressions (and anonymous methods) as well that return `void`.

[show more...](Analyzers\AvoidAsyncVoid.md)

## Conditional methods and attributes

- Dims the method invocations if the method has the `[Conditional]` annotation, e.g. `Debug.Assert(...)`.
- Dims the attribute usage if the attribute class has the `[Conditional]` annotation, e.g. `[SuppressMessage]`.

[show more...](Analyzers\ConditionalInvocations.md)

## Redundant invocations
- Analyzes the invocation of methods annotated with `[NotifyPropertyChangedInvocator]` from the class constructor. [show more...](Analyzers\RedundantInvocationOfPropertyChangeNotifiersFromConstructor.md)

# Context Actions

## Add code contract
- Suggests to add code contracts for commonly used scenarios. [show more...](Context Actions\AddContract.md)

## Annotate with

- `[ItemNotNull]`
- `[Pure]`
- `[MustUseReturnValue]`
- `[InstantHandle]`
- `[LinqTunnel]`

[show more...](Context Actions\AnnotateWith.md)

## Configure the `await` expression
- Suggests to add `.ConfigureAwait(false)`. [show more...](Context Actions\AddConfigureAwait.md)

## Remove inline assertion
- Suggests to remove the `AssertNotNull` expression. [show more...](Context Actions\RemoveInlineAssert.md)
