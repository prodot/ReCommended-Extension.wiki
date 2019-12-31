# Suggests configuring the `await` expression

## Applies to
* the `await` keyword when the awaitable expression is a `Task`, `Task<T>`, `ValueTask`, `ValueTask<T>` or another type with the accessible `ConfigureAwait` method that accepts a single `bool` parameter.
* the `await` keyword when used in `await using` statement
* the `await` keyword when used in `await foreach` statement

## Action
adds the `.ConfigureAwait(false)` expression.

## Current Limitations
* The context actions does not apply to `await using` declarations that are not within a _block_ statement.
* The context actions does not apply to `await using` declarations when more than one variable is declared.
* The context actions does not apply to `await using var` declarations.