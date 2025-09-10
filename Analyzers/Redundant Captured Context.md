Analyzes whether adding `.ConfigureAwait(false)` is recommended.

## Analyzer

Highlights the `await` keyword, if all following conditions are true:

- the _awaited_ expression is the last expression in the method (local functions declared at the end of the method do not count as _last_) or the _awaited_ expression is returned by the `return` statement
- `ConfigureAwait(...)` is not applied to the _awaited_ expression

## Applies to

- methods
- lambda expressions
- anonymous methods
- local functions

> [!TIP]
> A context action is always available to add the `ConfigureAwait(false)` expression.

> [!NOTE]
> The analyzer can be configured or deactivated in the ReSharper Options or Rider Settings dialog.