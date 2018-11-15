# Suggests configuring the `await` expression

## Applies to
the `await` keyword when the awaitable expression is a `Task`, `Task<T>`, or another type with the accessible `ConfigureAwait` method that accepts a single `bool` parameter.

## Action
adds the `.ConfigureAwait(false)` expression.
